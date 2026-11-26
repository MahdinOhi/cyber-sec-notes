---
title: LDAP Injection
aliases:
  - LDAPi
  - Lightweight Directory Access Protocol Injection
tags:
  - web-security
  - injection
  - ldap
  - authentication
  - owasp-a05
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# LDAP Injection

> [!info]+ Key idea
>
> LDAP injection happens when untrusted input is placed into a directory search filter. The attacker adds filter operators to change which directory entries match. The fix is to escape special characters and avoid building filters from raw input.

## 1. Fundamentals

LDAP injection is a vulnerability that targets directory services. LDAP stands for Lightweight Directory Access Protocol. It is a protocol for reading and maintaining hierarchical directories. Organizations use directories to store users, groups, and devices. Applications use LDAP to authenticate users and to look up directory information.

A directory search uses a filter. The filter is a small expression that describes which entries to return. If an application builds that filter from user input, an attacker can add filter syntax. The directory then matches entries the developer never intended.

### 1.1 What a directory looks like

A directory is a tree of entries. Each entry has attributes. A user entry might have attributes for a name, an email address, and a group. Entries are arranged under a base distinguished name. A search starts at that base and follows the filter.

This structure differs from a relational table. Instead of rows and columns, there are entries and attributes. The filter language has its own operators. It supports equality, comparison, wildcards, and logical combinations. Those operators are the target of injection.

A distinguished name uniquely identifies an entry. It is built from attribute values and reads from the specific entry up to the root of the tree. A search begins at a base distinguished name and may descend through the tree. Applications usually know the base in advance. The attacker's job is to change which entries under that base match the filter.

### 1.2 A short history

LDAP became widely deployed for corporate identity systems. Web applications began using it for single sign-on and user lookup. Security researchers found that login forms often placed a username directly into a filter. The same pattern as [[SQL-Injection]] appeared in a new language. Guidance now recommends escaping filter values and using dedicated APIs.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy directory entries. Do not test against any directory you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 Filter syntax

An LDAP filter is written in a compact prefix notation. An equality filter compares an attribute to a value. Logical filters combine conditions with AND or OR. A wildcard can match any sequence of characters. A negation filter excludes matches.

Special characters have meaning in a filter. An asterisk is a wildcard. Parentheses group expressions. A backslash introduces an escape. The equals sign separates attribute from value. If any of these appear in user input and are not escaped, the filter changes shape.

### 2.2 How a login filter can change

A typical login filter checks a user identifier and a password or a group membership. If the identifier is inserted raw, an attacker can close the comparison and add an OR condition. The directory then evaluates the new expression. The result can match many entries. The application may treat the first match as a successful login.

The attacker does not need to know the directory structure in advance. A few probes reveal which attributes are used. Error messages and changed responses provide feedback. This mirrors the discovery process in other injection families.

A common goal is to make a login filter match a privileged entry. If the application binds to the directory with a service account and then selects the first matching entry, a widened filter can select an administrator. The application then grants the session based on that entry. This is why the login decision must never depend on a filter that contains unescaped input.

Another goal is directory enumeration. A widened search can return many entries with names and email addresses. Even if passwords are not stored in the directory, the disclosure is serious. It gives an attacker a list of targets for phishing and password spraying.

### 2.3 Request and response flow

The browser sends a credential. The application builds a filter. The directory server evaluates it. Entries are returned. The application decides whether login succeeds.

```mermaid
flowchart TD
    A["Browser sends username"] --> B["Application builds LDAP filter"]
    B --> C["Directory server parses filter"]
    C --> D["Matching entries returned"]
    D --> E["Application checks result"]
    E --> F["Login decision"]
    B -. "Injection point" .-> G["Attacker text becomes filter operator"]
    G --> C
```

The injection point is where the username is joined into the filter. Everything after it trusts the attacker's syntax.

### 2.4 Special characters table

| Character | Meaning in a filter |
|---|---|
| Asterisk | Wildcard that matches any sequence |
| Left parenthesis | Begins a group or condition |
| Right parenthesis | Ends a group or condition |
| Backslash | Escape character |
| Null byte | Often terminates a string in native libraries |
| Equals sign | Separates attribute and value |

Escape these characters in every value that comes from a request. Prefer a library function that performs the escape. Do not write your own unless no library exists.

### 2.5 Vulnerable and secure code in Python

The example uses the `ldap3` library. The vulnerable form joins a username into a filter string. The secure form escapes the value.

```python
# Label: deliberately vulnerable Python LDAP lookup, lab use only.
from ldap3 import Server, Connection

def vulnerable_lookup(username):
    conn = Connection(Server("127.0.0.1"), auto_bind=True)
    # Mistake: raw input is placed inside the filter.
    conn.search(
        "ou=lab,dc=example,dc=test",
        "(uid=" + username + ")",
        attributes=["cn", "mail"],
    )
    return conn.entries

# Label: secure Python LDAP lookup with library escaping.
from ldap3.utils.conv import escape_filter_chars

def secure_lookup(username):
    if not isinstance(username, str) or len(username) > 64:
        raise ValueError("invalid username")
    safe = escape_filter_chars(username)
    conn = Connection(Server("127.0.0.1"), auto_bind=True)
    conn.search(
        "ou=lab,dc=example,dc=test",
        "(uid=" + safe + ")",
        attributes=["cn", "mail"],
    )
    return conn.entries
```

The secure version validates the type and length, then calls `escape_filter_chars`. That function converts special characters into escaped sequences. The directory treats them as literal characters in the value. The filter structure stays fixed.

Notice that the attribute name `uid` is a constant in both handlers. It never comes from the request. This is important. If the attacker could supply the attribute name, they could query any attribute in the directory. Keep attribute names under code control. If users must choose a search field, map their choice to a fixed allowlist of attribute names.

### 2.6 Express.js example

A Node.js application can use a similar approach.

```javascript
// Label: deliberately vulnerable Express LDAP lookup, lab use only.
app.post("/directory-vulnerable", async (req, res) => {
  const filter = "(uid=" + req.body.username + ")";
  const entries = await ldapSearch(filter);
  res.json({ count: entries.length });
});

// Label: secure Express LDAP lookup with escaping.
function escapeLdap(value) {
  return String(value).replace(/[\\*()\u0000]/g, (ch) =>
    "\\" + ch.charCodeAt(0).toString(16).padStart(2, "0")
  );
}

app.post("/directory-safe", async (req, res) => {
  const username = String(req.body.username || "");
  if (!/^[A-Za-z0-9_-]{1,64}$/.test(username)) {
    return res.status(400).json({ error: "invalid username" });
  }
  const filter = "(uid=" + escapeLdap(username) + ")";
  const entries = await ldapSearch(filter);
  res.json({ count: entries.length });
});
```

The helper escapes special characters. The handler also validates the username shape. In practice, prefer a maintained library escape function over a handwritten one. The helper is shown to explain what escaping does.

### 2.7 Django integration

A Django application might query LDAP through a third-party package. Use the package's filter builder. Do not assemble filter text with string concatenation. Pass validated values to the builder and let it escape them.

## 3. Security analysis

### 3.1 Root cause

The root cause is treating a request value as filter syntax. Escaping converts syntax characters into data. Validation reduces the set of values that reach the directory. Together they keep the filter structure under code control.

### 3.2 Affected component

The affected component is the authentication or directory lookup layer. Login forms, user search pages, and group membership checks are common. Any feature that queries a directory with user input deserves review.

### 3.3 Prerequisites

The attacker needs an injectable filter and a response that reveals whether entries matched. Login forms provide a clear signal through success or failure. Search pages provide a signal through returned entries.

### 3.4 Impact

The impact includes authentication bypass, disclosure of directory entries, and privilege escalation through group manipulation. A directory often holds the organization's identity data. A successful attack can expose names, email addresses, and group memberships.

### 3.5 Detection

Static analysis flags string-built filters. Code review finds missing escape calls. Dynamic testing sends a harmless wildcard and observes whether the result set changes. Runtime detection watches for searches that return unusually large entry sets.

> [!note]+ Illustrative entries
>
> Any directory entries shown in examples are illustrative. They were not captured from a live directory.

## 4. Prevention and mitigation

### 4.1 Primary control

Escape every value placed in a filter. Use the escape function provided by your LDAP library. Keep the attribute names and the filter structure in code. Insert only escaped values.

### 4.2 Input validation

Validate the expected shape. A username might allow letters, digits, underscores, and hyphens. Reject anything else. Validation is a strong secondary control here because directory identifiers often have a narrow shape.

### 4.3 Bind and authorization

Use a dedicated service account to query the directory. Give it read access only to the needed branches. Do not bind as the user being authenticated and then trust arbitrary searches. Apply authorization checks after the lookup.

### 4.4 Secondary controls

- Hide detailed directory errors from users.
- Rate limit authentication attempts.
- Log search filters safely after sanitizing values.
- Monitor for searches that return many entries.
- Keep directory servers patched.

### 4.5 Common mistakes

A common mistake is to escape only the closing parenthesis. A wildcard can widen a search just as effectively. Another is to use a denylist of characters. Denylists miss encodings and new syntax. Escape all defined special characters with a library function.

A second mistake is to escape at the wrong layer. If one layer decodes the value after escaping, the special character returns. Escape immediately before building the filter. A third mistake is to trust values that came from the directory. A value read from an entry and reused in a new filter is still data that must be escaped. This is the same second-order pattern seen in [[SQL-Injection]].

## 5. Practical implementation in the lab

### 5.1 Environment

Run an LDAP server in a container on `127.0.0.1`. Create dummy entries under a test base. Use a virtual environment for the Python client. Record the server and library versions.

```text
dn: uid=alice,ou=lab,dc=example,dc=test
objectClass: inetOrgPerson
uid: alice
cn: Alice Dummy
mail: alice@example.test
```

This is an illustrative LDIF entry. It defines one dummy user. Import it only into the local lab directory.

### 5.2 Observing a normal lookup

Run the secure lookup with a dummy username. Record the number of entries.

```python
# Label: local lab demonstration call.
entries = secure_lookup("alice")
print(len(entries))
```

Expected illustrative output:

```text
1
```

This value is illustrative. It was not captured from a live directory.

### 5.3 Testing the filter boundary

In your own lab, send a value containing a wildcard to the vulnerable handler and to the secure handler. Compare the number of entries returned. A wider result on the vulnerable route confirms the flaw. Record both counts. Use only dummy entries.

### 5.4 Testing the secure route

Send the same value to `/directory-safe`. It should be rejected by validation. If it passes validation, the escape function should keep it literal. The result should not widen.

### 5.5 Verification checklist

1. Confirm no filter string contains a raw request value.
2. Confirm an escape function is called on every value.
3. Confirm validation rejects unexpected shapes.
4. Confirm the service account has limited rights.
5. Confirm directory errors are not returned to users.

### 5.6 Troubleshooting the lab

- If the connection fails, check the server address and bind credentials.
- If no entries return, confirm the base distinguished name.
- If escaping fails, confirm the library version and function name.
- If validation rejects valid users, adjust the allowlist pattern.

## 6. Advanced topics

### 6.1 Blind LDAP injection

If the application hides entry counts, an attacker can use true or false questions. A filter that matches at least one entry produces one response. A filter that matches none produces another. This mirrors [[Boolean-Based-SQL-Injection]]. Rate limiting slows extraction but does not fix the flaw.

### 6.2 Null bytes and native libraries

Some native directory libraries treat a null byte as the end of a string. An attacker can place a null byte to truncate a filter. Modern managed libraries usually reject null bytes. Validate and reject them explicitly.

### 6.3 Relationship to authentication systems

LDAP is often used by single sign-on systems. Directory data may feed authorization decisions. An injected filter can therefore affect both authentication and authorization. Review the whole identity flow. See `11-Identity-and-Access-Management/` for the broader context.

### 6.4 Secure development practices

Add a static analysis rule that flags concatenated filters. Use a directory abstraction layer that escapes by default. Write tests that pass wildcard characters to every filter input and assert a narrow result. Train reviewers to check escape calls.

### 6.5 Defense in depth summary

Escape values as the primary control. Validate shapes, limit service account rights, and monitor searches. Only escaping removes the root cause.

LDAP injection belongs to the A05 Injection category in the OWASP Top 10 2025. Read [[A05-2025-Injection]] for the category context. The related [[XPath-Injection]] targets a different query language but follows the same pattern.

### 6.6 Filter grammar in detail

A filter is built from assertions. An assertion has an attribute, an operator, and a value. Operators include equality, approximate match, greater or equal, less or equal, present, and substring. Logical operators combine assertions into a tree. The tree is written in prefix form, so the operator comes before its operands.

An equality assertion is written as an attribute name, an equals sign, and a value. A present assertion checks that an attribute exists. A substring assertion uses asterisks to mark a match anywhere in the value. Understanding these forms explains why a single asterisk in user input can widen a search so dramatically.

Values can contain escaped characters. A backslash followed by two hexadecimal digits represents a byte. A correct escape function converts each special character into this form. The directory then reads the value literally. A handwritten escape that only handles parentheses will miss wildcards and backslashes. Use a library function.

### 6.7 Directory architecture considerations

Large organizations replicate directories across sites. An application may query a local replica. A broad search caused by injection can load every replica. This can degrade identity services for the whole organization. Rate limits help but do not fix the filter.

Directory servers support access control rules that limit what a bind identity can read. Configure these rules so a compromised application account cannot read the entire tree. Combine this with application-level authorization. Do not assume that directory access control alone protects user data.

### 6.8 Detection engineering

A security team can detect injection by watching search filters. Log the filter structure with values redacted. Alert on filters that contain unexpected operators, such as an OR where the application normally uses AND. Alert on searches that return far more entries than usual. Combine these signals with request rates from a single source.

Logs must be sanitized. A raw filter may contain a password that the user typed. Redact values before writing. This protects user privacy and prevents log injection, described in [[Log-Injection]].

### 6.9 Testing matrix for the lab

Use a small matrix when you test your own application.

| Input type | Expected secure behaviour |
|---|---|
| Normal username | One matching entry |
| Value with asterisk | Rejected or treated literally |
| Value with parenthesis | Rejected or escaped |
| Value with backslash | Rejected or escaped |
| Very long value | Rejected by length check |
| Null byte | Rejected by validation |

Run each case against both handlers. Record whether the result set changes. The secure handler should either reject the value or return the same narrow result. Any widening is a defect.

## 7. Summary

LDAP injection changes a directory filter through user input. It can bypass authentication and expose identity data. Escape special characters with a library function and validate input shapes. Use a limited service account and monitor searches. Test only in a local lab.

> [!important]+ Key takeaway
>
> A filter built with string concatenation is a defect. Escape every value and keep the filter structure in code.

## 8. Operational Notes

### 8.1 Directory account design

Use a dedicated service account for directory queries. Give it read access only to the branches the application needs. Do not bind as the user being authenticated and then issue arbitrary searches. Least privilege limits the damage of a widened filter.

### 8.2 Search monitoring

Alert on searches that return far more entries than expected. Alert on filters containing unexpected operators. Redact values before logging. A directory holds identity data, so logs must be protected.

### 8.3 Lab evidence

Record the filter structure, the escape function, and the validation rule. Note the directory server version. State that entries are illustrative if you did not capture them.

## References

- [OWASP LDAP Injection](https://owasp.org/www-community/attacks/LDAP_Injection) — OWASP. Version: current. Accessed 2026-11-26.
- [RFC 4515: Lightweight Directory Access Protocol (LDAP): String Representation of Search Filters](https://www.rfc-editor.org/rfc/rfc4515) — IETF. Version: 2006. Accessed 2026-11-26.
- [PortSwigger LDAP injection](https://portswigger.net/web-security/ldap) — PortSwigger. Version: current. Accessed 2026-11-26.
- [ldap3 documentation](https://ldap3.readthedocs.io/en/latest/) — ldap3 project. Version: current. Accessed 2026-11-26.
- [OWASP A05:2025 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Version: 2025. Accessed 2026-11-26.
- [CWE-90: Improper Neutralization of Special Elements used in an LDAP Query](https://cwe.mitre.org/data/definitions/90.html) — MITRE. Version: current. Accessed 2026-11-26.
