---
title: SQL Injection Fix Lab
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - lab
  - sql-injection
  - parameterization
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
  - https://docs.python.org/3/library/sqlite3.html
---

# SQL Injection Fix Lab

> [!info]+ Key idea
>
> This lab demonstrates SQL injection against a local synthetic database and then fixes it with bound parameters. The learner proves the fix with a regression test.

## Lab Title

SQL Injection Fix Lab

## Objective

By the end of this lab, the learner can explain how string concatenation changes a query, reproduce the effect with a harmless marker, replace concatenation with bound parameters, and verify the fix with a repeatable Python test.

## Difficulty

Intermediate. The learner needs basic Python and SQL knowledge. No database server is required because the lab uses an in-memory SQLite database.

## Estimated Duration

60 to 90 minutes. Setup takes 10 minutes. Demonstration takes 20 minutes. The fix and tests take 30 minutes. Review takes 20 minutes.

## Required Knowledge

- Basic `SELECT` statements.
- Python functions and tuples.
- The idea that user input is untrusted.
- [[37-SQL-Parameterization]] explains the background.

## Prerequisites

1. Python 3.9 or later.
2. A local working directory.
3. No network access is required.
4. No real database credentials. The lab uses `sqlite3` in memory.

## Environment Setup

Create a working directory and a virtual environment.

```bash
mkdir -p sql-fix-lab && cd sql-fix-lab
python -m venv .venv
```

No third-party package is needed. Confirm Python works.

```bash
python --version
```

Explanation: the command prints the installed version. The code in this lab uses only the standard library, so it works on Python 3.9 and later.

## Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.9+ | Run the vulnerable and corrected functions | Preinstalled or from official installer |
| sqlite3 module | In-memory database | Included with Python |
| Text editor | Edit the script | Any editor |
| Optional Flask | HTTP demonstration | `pip install flask` |

## Dataset or Sample Configuration

The dataset is two synthetic users. No personal data is used.

```python
SYNTHETIC_USERS = [
    (1, "alice", "synthetic-one@example.test"),
    (2, "bob", "synthetic-two@example.test"),
]
```

The test marker is `alice' OR '1'='1`. It changes the condition of a concatenated query without deleting or modifying data. It is harmless by design.

## Step-by-Step Procedure

1. Create a Python file named `sqli_lab.py`.
2. Add the synthetic dataset and a function that builds an in-memory database.
3. Add the vulnerable lookup function using concatenation.
4. Add the corrected lookup function using a bound parameter.
5. Run the demonstration and record how many rows each function returns.
6. Add a dynamic sort case and fix it with an allowlist.
7. Write a regression test that fails if the concatenated function returns more than one row for the marker.
8. Run the test twice, once against each implementation.
9. Record the results in a short table.
10. Delete the file at cleanup.

## Commands and Code

Purpose: demonstrate the difference between concatenated and parameterized queries on local synthetic data.
Prerequisites: Python 3.9 or later. Dependencies: standard library only. Installation: none.

```python
import sqlite3

MARKER = "alice' OR '1'='1"

def build_database() -> sqlite3.Connection:
    connection = sqlite3.connect(":memory:")
    connection.execute("CREATE TABLE users (id INTEGER, name TEXT, email TEXT)")
    connection.executemany(
        "INSERT INTO users VALUES (?, ?, ?)",
        [
            (1, "alice", "synthetic-one@example.test"),
            (2, "bob", "synthetic-two@example.test"),
        ],
    )
    return connection

def vulnerable_lookup(connection, name: str):
    sql = "SELECT id, email FROM users WHERE name = '" + name + "'"
    return connection.execute(sql).fetchall()

def corrected_lookup(connection, name: str):
    return connection.execute(
        "SELECT id, email FROM users WHERE name = ?", (name,)
    ).fetchall()

if __name__ == "__main__":
    db = build_database()
    print("vulnerable rows:", len(vulnerable_lookup(db, MARKER)))
    print("corrected rows:", len(corrected_lookup(db, MARKER)))
    db.close()
```

Explanation: the vulnerable function builds SQL text from the supplied name. The marker closes the quoted string and adds an always-true condition, so the query returns both users. The corrected function passes the name as a parameter, so the database looks for a user with that exact unusual name and returns no rows.

Expected output format: two lines with row counts. The vulnerable count should be 2 and the corrected count should be 0. This note does not claim execution. Code status: NOT_TESTED.

### Dynamic Sort Fix

```python
SORT_OPTIONS = {
    "name": "name ASC",
    "email": "email DESC",
}

def sorted_users(connection, choice: str):
    clause = SORT_OPTIONS.get(choice)
    if clause is None:
        raise ValueError("unsupported sort")
    return connection.execute(
        f"SELECT id, name, email FROM users ORDER BY {clause}"
    ).fetchall()
```

Explanation: placeholders cannot represent column names. The function maps a user choice to a fixed trusted clause. An unknown choice raises an error. Code status: NOT_TESTED.

### Regression Test

```python
def test_parameterization():
    db = build_database()
    rows = corrected_lookup(db, MARKER)
    assert rows == [], "unexpected rows for synthetic marker"
    assert len(vulnerable_lookup(db, MARKER)) == 2, "demonstration changed"
    db.close()
```

Explanation: the assertion records the expected safe behaviour. The second assertion keeps the demonstration honest: if the vulnerable function stops returning two rows, the test setup has changed.

## Expected Results

- The vulnerable function returns two rows for the marker.
- The corrected function returns zero rows for the marker.
- A normal name such as `alice` returns one row from both functions.
- The dynamic sort function rejects an unknown choice.
- The regression test passes against the corrected function.

If the counts are reversed or the same, the database was not built as described. Check the insert statements.

## Technical Explanation

A database parses a SQL statement into a structure before executing it. Concatenation happens in the application, before the database sees the statement. The database cannot tell which part came from the developer and which part came from the user.

```mermaid
flowchart TD
  A["Application builds SQL text"] --> B["Database parses the statement"]
  B --> C["Database executes"]
  D["Application sends SQL with placeholders"] --> E["Database parses structure"]
  E --> F["Application sends values"]
  F --> G["Database binds values and executes"]
```

The diagram contrasts the two paths. In the safe path, parsing happens before values arrive. The attacker can control a value but not the structure.

Parameterization is not validation. A bound value can still be too long or semantically wrong. Validate length and type separately, as described in [[36-Input-Validation-and-Output-Encoding]].

### Why the Marker Works

The marker `alice' OR '1'='1` contains a quote that closes the string literal in the concatenated query. The text that follows becomes part of the SQL condition. Because `1=1` is always true, every row matches. This is enough to demonstrate structural change without deleting, updating, or reading data outside the lab.

In the parameterized version, the same string is sent as a value. The database compares it literally with the `name` column. No user in the synthetic set has that name, so no rows are returned. The difference in row count is the evidence.

### What the Fix Does Not Do

The corrected function still returns data to any caller who asks. In a real application you must add authentication and authorization before returning order or user information. See [[40-API-Authorization-and-Rate-Limiting]]. The fix also does not limit the number of rows a query can return. Add a `LIMIT` clause for large tables.

### Applying the Pattern Everywhere

A single fixed function is not enough if another handler builds SQL by concatenation. Search the whole codebase for string formatting near SQL keywords. Check stored procedures, reporting queries, and background jobs. A second-order flaw can appear in code that never receives user input directly.

## Verification

The lab is complete when all of the following hold.

1. The vulnerable demonstration returns two rows for the marker.
2. The corrected function returns no rows for the marker.
3. A normal name returns the expected single row in both versions.
4. The dynamic sort allowlist rejects an unknown option.
5. The regression test passes.
6. The explanation names the root cause as mixing code and data, not merely special characters.

### Evidence to Keep

Save the two row counts and the exact marker string in a short record. Add the function name and the date. This record is enough to reproduce the demonstration later. It also supports a code review comment that explains why concatenation was removed.

Do not save database dumps. The synthetic data has no value outside the lab, and a dump teaches nothing that the row counts do not.

## Troubleshooting

- If both functions return the same count, check that the vulnerable query uses string concatenation.
- If the corrected query raises a syntax error, check that the placeholder has no surrounding quotes.
- If no rows appear for `alice`, confirm the insert statements ran.
- If the sort function raises for a valid choice, check the dictionary keys for typos.
- If assertions fail, print the actual rows before changing the code.
- If the marker is rejected by the shell, quote it when passing it as a command-line argument.
- If the in-memory database is empty, check that `executemany` ran before the first query.

### Understanding Assertion Failures

An assertion failure is useful information. It means your mental model and the observed behaviour differ. Read the actual value before editing the test. In this lab, a failing assertion usually means the setup data changed or the wrong function was called. Never change an assertion to match an unexpected result without explaining why.

### Extending the Lab

Once the basic demonstration works, add three variations.

1. Change the marker to a value with a semicolon and observe whether the database accepts stacked statements. SQLite in this configuration usually rejects them, which is a useful lesson about database-specific behaviour.
2. Add a third synthetic user and confirm that the vulnerable query still returns all rows. This shows that the impact grows with the table size.
3. Add a `LIMIT 1` clause to the vulnerable query and observe that the row count no longer proves injection. This teaches why blind techniques exist.

Record each variation in the journal with the observed result. Do not add a destructive statement to any variation.

### Why the Database Is In Memory

An in-memory database keeps the lab self-contained. There is no server to install, no credentials to manage, and no data to leak. The behaviour of parameter binding is the same as with a server database for the purpose of this lesson.

The limitation is that connection and transaction behaviour differs. A production application needs connection pooling, timeouts, and careful transaction handling. Those topics belong to a database course, not to this lab.

## Security Considerations

All data is synthetic. The marker is harmless. Do not replace it with a destructive payload, and do not point the code at a shared database. The in-memory database disappears when the process ends.

In a real application, parameterization must be applied to every query, including updates, deletes, and queries inside stored procedures. See [[09-A05-2025-Injection]] and [[28-WSTG]] for wider context.

### Safe Experimentation

Keep every value in the lab synthetic. The marker is designed to change a condition, not to read unrelated tables or modify data. There is no need for a more aggressive payload to learn the lesson. A smaller payload is also easier to explain in a report.

If you want to see how a blind injection appears, ask a true or false question through a controlled value and observe the difference in row counts. This stays within the in-memory dataset and still demonstrates the principle.

### Connecting to the Standard

An ASVS requirement about injection prevention is satisfied by a consistent parameterization policy. A WSTG input validation test answers whether the policy works in practice. Keeping the two linked prevents a situation where the code is correct in one module and vulnerable in another. See [[27-ASVS]] and [[28-WSTG]].

## Cleanup

1. Close the database connection.
2. Delete `sqli_lab.py` and any generated files.
3. Remove the virtual environment if you created one.
4. Confirm that no process is holding the lab directory.

### Before You Finish

Check that your journal contains both row counts, the marker string, and the date. Confirm that the file `sqli_lab.py` is the only artefact you created. If you added a virtual environment, list it for deletion. A clean finish makes the next lab easier to start.

### What You Should Be Able to Explain

You should be able to tell another learner why the database treats the marker differently in the two functions. You should also be able to say why a dynamic column name needs an allowlist rather than a placeholder. If either explanation is unclear, revisit the Technical Explanation before moving on.

### Where This Leads

The same pattern appears in every data access layer. In a larger application, the next step is to find all query construction sites and apply one consistent helper. [[31-Dependency-Check]] covers a different supply-chain risk, while [[37-SQL-Parameterization]] gives the full reference for this one.

### Final Reflection

Think about the difference between a vulnerability class and a specific payload. The payload in this lab is harmless, but the class is serious because the same mistake can expose any table the database account can read. Fixing the class means changing how queries are built everywhere, not blocking one string.

Consider how you would explain this to a developer who has never studied security. You could say: "We used to send the user's words as part of the question. Now we send the question first and the words separately." That explanation is accurate and does not require knowledge of SQL dialects.

Keep this reflection with your lab notes. When you meet a new database technology, the same idea applies even if the placeholder syntax is different. The principle travels; the syntax does not.

### One More Check

Before closing the note, change the marker to a normal name and confirm that both functions return the same single row. This proves that the fix did not break legitimate behaviour. A fix that blocks all input is not a fix; it is an outage. Record both the malicious-marker result and the legitimate-name result together so that the evidence is balanced and complete. A reviewer who sees both numbers can confirm that the control works without breaking normal access, which is the standard every fix should meet. Keep the record short, but keep it specific enough that another learner can repeat the two checks exactly.

## Review Questions

1. Why does the marker change the concatenated query but not the parameterized one?
2. Why can placeholders not represent column names?
3. What additional validation does a bound parameter not provide?
4. How would you test a stored procedure for the same flaw?
5. Why is a second-order injection harder to find with a single request?

## References

- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Query Parameterization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [Python sqlite3 documentation](https://docs.python.org/3/library/sqlite3.html) — Python Software Foundation. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
