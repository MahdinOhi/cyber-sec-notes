---
title: XPath Injection
aliases:
  - XPathi
  - XML Path Injection
tags:
  - web-security
  - injection
  - xpath
  - xml
  - owasp-a05
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# XPath Injection

> [!info]+ Key idea
>
> XPath injection happens when untrusted input is placed into an XML path expression. The attacker adds path syntax to select nodes the developer never intended. The fix is to avoid building expressions from input and to use parameterized or precompiled queries where available.

## 1. Fundamentals

XPath is a language for selecting parts of an XML document. XML stands for Extensible Markup Language. It stores data in nested elements with tags. XPath expressions describe a path through that tree. Applications use XPath to read configuration files, user records, and document stores.

XPath injection is the abuse of that selection process. If an application inserts a request value into an XPath expression, the attacker can change which nodes are selected. The result can expose data from elsewhere in the document.

### 1.1 Why XPath is attractive to attackers

XPath has no concept of privileges. A query reads whatever the document contains. If an application uses one XML file to hold many users' records, a widened expression can return all of them. There is also no standard prepared-statement mechanism in the original language. This makes safe construction more dependent on careful coding than in SQL.

### 1.2 A short history

XPath injection was demonstrated in the early 2000s. Researchers showed that login forms backed by XML could be bypassed. The flaw gained attention because XML was often used in lightweight applications that lacked database servers. The pattern remains relevant in legacy systems and in configuration processing.

### 1.3 Comparison with SQL injection

The two flaws are close relatives.

| Property | SQL injection | XPath injection |
|---|---|---|
| Query target | Relational database | XML document tree |
| Language | SQL | XPath |
| Access control in query engine | Yes, through database roles | No built-in model |
| Prepared statements | Standard in drivers | Varies by library |
| Primary fix | Bound parameters | Variables or fixed expressions |

The table explains why XPath injection can be more damaging per request. There is no directory of roles inside the expression engine to slow an attacker down.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy XML data. Do not test against any system you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 XPath expression structure

An XPath expression is built from steps. Each step selects elements by name or by a condition. A condition is written in square brackets. Conditions can compare values and combine tests with logical operators. Functions can count nodes or compare strings.

Special characters have meaning. A single quote or double quote delimits a string. Square brackets open a predicate. Slashes separate steps. An asterisk selects all elements. Parentheses group expressions. If these appear in user input without handling, the expression changes.

### 2.2 How a login expression changes

A typical login expression selects a user element whose username and password match. If the username is inserted raw, an attacker can close the string and add an OR condition. The expression then selects a different set of nodes. The application may take the first node as the authenticated user.

The attack is similar to [[SQL-Injection]], but the target is a node tree. The attacker does not need to know the whole document. A few probes reveal element names and structure.

### 2.3 Request and response flow

The browser sends a value. The application builds an expression. The XML parser evaluates it against a document. Nodes are returned. The application renders a result.

```mermaid
flowchart TD
    A["Browser sends value"] --> B["Application builds XPath expression"]
    B --> C["XML parser evaluates expression"]
    C --> D["Nodes selected from document"]
    D --> E["Application renders result"]
    B -. "Injection point" .-> F["Attacker text becomes path syntax"]
    F --> C
```

The injection point is the expression builder. Everything after it assumes the expression is trusted.

### 2.4 Sign characters table

| Character | Meaning in XPath |
|---|---|
| Single or double quote | Delimits a string value |
| Square brackets | Opens a predicate condition |
| Slash | Separates path steps |
| Asterisk | Selects all matching elements |
| Parentheses | Groups a subexpression |
| At sign | Refers to an attribute |

Escape or reject these characters in any value that enters an expression.

The safest approach does not try to escape at all. It keeps the expression string constant and passes values through a variable mechanism. When that is not available, the application can select a fixed set of nodes and compare in code. Both approaches avoid the parser's interpretation of user text. Escaping should be a last resort because it depends on correct handling of every special character.

### 2.5 Vulnerable and secure code in Python

The example uses the `lxml` library. The vulnerable form builds an expression with string concatenation. The secure form uses a variable reference.

```python
# Label: deliberately vulnerable Python XPath lookup, lab use only.
from lxml import etree

TREE = etree.parse("lab_users.xml")

def vulnerable_login(username, password):
    expr = (
        "//user[name='" + username + "' "
        "and password='" + password + "']"
    )
    return TREE.xpath(expr)

# Label: secure Python XPath lookup with an external variable.
def secure_login(username, password):
    if not isinstance(username, str) or not isinstance(password, str):
        raise ValueError("credentials must be strings")
    if not username.isalnum() or len(username) > 64:
        raise ValueError("invalid username")
    expr = "//user[name=$user and passwordHash=$ph]"
    return TREE.xpath(
        expr,
        user=username,
        ph=password,
    )
```

The secure expression contains `$user` and `$ph`. These are variable references. The values are supplied as keyword arguments to `xpath`. The parser binds them as data. They cannot become path syntax. This is the XPath equivalent of a bound parameter.

Note that the secure version uses a password hash field. Store hashes, not plain passwords. See `04-Cryptography/` for hashing theory.

### 2.6 JavaScript example

A Node.js application can use an XML library with variable support.

```javascript
// Label: deliberately vulnerable JavaScript XPath lookup, lab use only.
function vulnerableFind(name) {
  const expr = "//user[name='" + name + "']";
  return xpath.select(expr, doc);
}

// Label: secure JavaScript XPath lookup with a variable map.
function secureFind(name) {
  if (typeof name !== "string" || !/^[A-Za-z0-9_-]{1,64}$/.test(name)) {
    throw new Error("invalid name");
  }
  return xpath.select("//user[name=$name]", doc, {
    variables: { name: name },
  });
}
```

The exact variable syntax depends on the library. Check the documentation. If the library does not support variables, build a fixed expression and filter the returned nodes in application code instead.

### 2.7 Django context

A Django application may read XML configuration through a helper. Apply the same rule. Do not join request values into an expression. If variables are not supported, select a broad but fixed set of nodes and compare values in Python. That keeps the expression under code control.

## 3. Security analysis

### 3.1 Root cause

The root cause is building a query expression from untrusted input. XPath has no built-in privilege model, so a widened expression exposes whatever is in the document. Variable binding or fixed expressions keep the structure under code control.

### 3.2 Affected component

The affected component is any code that evaluates XPath from request data. Login forms, search features, and XML configuration readers are common. Legacy applications are more likely to use this pattern.

### 3.3 Prerequisites

The attacker needs an injectable expression and a response that reveals selected nodes. A login form provides a success or failure signal. A search page provides a list of results.

### 3.4 Impact

The impact includes authentication bypass and disclosure of all data in the XML document. Because there is no access control in XPath, an attacker can read fields that the page was never meant to show. If the document holds credentials or tokens, the breach is severe.

A second impact is integrity. Some XPath APIs support mutation through extensions. If the application uses an expression to decide which node to update, a widened expression can change the wrong records. A third impact is availability. A complex expression over a large document can consume CPU and memory. Keep expression complexity bounded.

### 3.5 Detection

Static analysis finds concatenated expressions. Code review finds calls to XPath evaluation with dynamic strings. Dynamic testing sends a quote and a harmless condition and watches for a changed result. Runtime detection watches for expressions that select unusually many nodes.

> [!note]+ Illustrative nodes
>
> Any nodes shown in examples are illustrative. They were not captured from a live document.

## 4. Prevention and mitigation

### 4.1 Primary control

Use variable binding where the library supports it. Keep the expression string fixed. Pass values as separate arguments. If binding is unavailable, select nodes with a fixed expression and filter values in application code.

### 4.2 Input validation

Validate values before use. A username with letters and digits only is easy to check. Reject quotes, brackets, and slashes. Validation is a supporting control, not the primary fix.

### 4.3 Safer alternatives

Store user records in a database with proper access control instead of a single XML file. A database can enforce privileges and use parameterized queries. XML remains useful for configuration and document exchange, but it is a poor user store.

### 4.4 Secondary controls

- Hide detailed parser errors.
- Apply least privilege to the file containing the XML.
- Validate the XML structure on load.
- Monitor for large result sets.
- Keep libraries patched.

### 4.5 Common mistakes

A common mistake is to escape only quotes. Brackets and slashes can also change an expression. Another is to assume XML is harmless because it is a file format. A query language over XML is still code. A third mistake is to parse XML from untrusted sources without safe parser configuration. See [[XML-Injection]] and the XXE note in this chapter.

## 5. Practical implementation in the lab

### 5.1 Environment

Create a local Python project with `lxml`. Place a dummy XML file in the project directory. Bind any service to `127.0.0.1`. Record library versions.

```xml
<!-- Label: dummy XML data for the local lab. -->
<users>
  <user>
    <name>alice</name>
    <passwordHash>dummy-hash-a</passwordHash>
    <role>student</role>
  </user>
  <user>
    <name>bob</name>
    <passwordHash>dummy-hash-b</passwordHash>
    <role>admin</role>
  </user>
</users>
```

This XML holds two dummy users. Use it only in the local lab.

### 5.2 Observing a normal lookup

Call the secure function with a dummy name. Record the number of nodes.

```python
# Label: local lab demonstration call.
print(len(secure_login("alice", "dummy-hash-a")))
```

Expected illustrative output:

```text
1
```

This value is illustrative. It was not captured from a live run.

### 5.3 Testing the expression boundary

In your own lab, pass a value containing a quote to the vulnerable function and the secure function. Compare the number of nodes. A wider result on the vulnerable route confirms the flaw. Record both outcomes. Use only dummy data.

### 5.4 Testing the secure route

Pass the same value to the secure function. It should either raise a validation error or return no nodes. It must not return a wider set. Confirm that the expression string in the code contains only variable references.

### 5.5 Verification checklist

1. Confirm no expression string contains a request value.
2. Confirm variable binding is used or fixed expressions are filtered in code.
3. Confirm validation rejects path characters.
4. Confirm password hashes are used.
5. Confirm parser errors are hidden from users.

### 5.6 Troubleshooting the lab

- If the file cannot be parsed, check the XML declaration and path.
- If variables are ignored, confirm the library supports them.
- If validation rejects valid names, adjust the pattern.
- If both functions return the same wide result, check the expression string.

## 6. Advanced topics

### 6.1 Blind XPath injection

When results are hidden, an attacker can ask true or false questions. An expression that selects a node produces one response. An expression that selects nothing produces another. This mirrors [[Boolean-Based-SQL-Injection]]. Rate limiting slows extraction but does not fix the flaw.

### 6.2 XML external entities

XPath injection and external entity attacks both involve XML. They are different flaws. XPath injection changes a query. External entities make the parser read files or network resources. Read [[XML-Injection]] and the XXE note in this chapter for the parser side.

### 6.3 Authorization after selection

Even with a correct expression, the application must authorize the result. A user record returned by a query does not grant access by itself. Check the session's identity against the selected node. This prevents a flaw in one layer from becoming a full breach.

### 6.4 Secure development practices

Add a code review rule for XPath calls. Prefer a database for user data. Write a test that passes a quote to every expression input and asserts no wide result. Keep XML parsing separate from credential handling.

### 6.5 Defense in depth summary

Use variable binding as the primary control. Add validation, safe parser configuration, and authorization checks. Only binding removes the root cause.

XPath injection belongs to the A05 Injection category in the OWASP Top 10 2025. Read [[A05-2025-Injection]] for the category context. Related parser risks are covered in [[XML-Injection]] and [[XML-External-Entity]].

### 6.6 Expression construction patterns

There are three common ways to build an XPath query. The first is direct concatenation, which is unsafe. The second is string formatting with escaped values, which is fragile. The third is variable binding, which is safe. A fourth option is to select a fixed set of nodes and compare values in application code. That option is safe even when the library lacks variable support.

The fourth option deserves attention. Suppose the application needs to find a user by name. It can select all `user` nodes with the fixed expression `//user`. It can then loop through the nodes in Python and compare the `name` text to the validated input. This avoids dynamic expressions entirely. The cost is performance on large documents. For small configuration files, the cost is acceptable. For large user stores, use a database.

### 6.7 XPath versions and functions

XPath 1.0 is still widely supported. XPath 2.0 and 3.1 add richer types and functions. Some functions can access documents outside the current one. A function such as `doc()` can load another XML file. If user input reaches such a function, the impact grows beyond the current document. Disable external document access where the library allows it. Keep parsers updated.

String comparison functions can be abused to extract data one character at a time. An attacker can ask whether the first character of a value is a given letter. The response tells them yes or no. This is the same inference pattern used in blind SQL injection. The defence is the same: do not let input become expression text.

### 6.8 Directory and configuration use cases

XPath often reads configuration files. A web application might store route definitions or feature flags in XML. If a request value selects a configuration node, an attacker may enable a disabled feature or read a secret. Treat configuration data as sensitive. Do not let user input decide which part of it is read.

Another use case is document retrieval. A content management system may store articles as XML. A search feature that builds XPath from a query string can be abused to read unpublished content. Use a search index instead of raw XPath for user-facing search.

### 6.9 Detection engineering

Log expression structure with values redacted. Alert when an expression contains a quote or bracket in a position where the application normally places a value. Alert when a query returns far more nodes than usual. Combine these with request rate from a single source. Keep logs sanitized so credentials are not stored in plain text.

### 6.10 Testing matrix

Use a small matrix when testing your own application.

| Input | Expected secure result |
|---|---|
| Normal name | One node or no nodes |
| Single quote | Rejected or treated as data |
| Bracket expression | Rejected or treated as data |
| Slash sequence | Rejected or treated as data |
| Wildcard | Rejected or treated as data |
| Very long string | Rejected by validation |

Record the outcome for each case on both the vulnerable and secure paths. A secure result never widens the node set based on syntax.

## 7. Summary

XPath injection changes an XML path expression through user input. It can bypass login and expose every node in a document. Use variable binding or fixed expressions with code-side filtering. Validate input and store user data in a database. Test only in a local lab.

> [!important]+ Key takeaway
>
> An XPath string built from request data is a defect. Keep the expression fixed and bind values separately.

## 8. Operational Notes

### 8.1 Avoiding dynamic expressions

When the library lacks variable support, select a fixed node set and compare values in application code. The expression stays constant. This pattern is slower on large documents but safe. Use it for configuration files and small data sets.

### 8.2 Authorization after selection

A returned node does not grant access. Check the session identity against the node before acting. A correct query with a missing authorization check is still a flaw. Review both layers together.

### 8.3 Lab evidence

Record the expression string and confirm it contains no request value. Note the library version. State that node counts are illustrative if you did not capture them.

## References

- [OWASP XPath Injection](https://owasp.org/www-community/attacks/XPATH_Injection) — OWASP. Version: current. Accessed 2026-11-26.
- [W3C XML Path Language (XPath) 3.1](https://www.w3.org/TR/xpath-31/) — W3C. Version: 3.1. Accessed 2026-11-26.
- [lxml: XPath and XSLT with XPath variables](https://lxml.de/xpathxslt.html) — lxml project. Version: current. Accessed 2026-11-26.
- [PortSwigger XPath injection](https://portswigger.net/web-security/xpath-injection) — PortSwigger. Version: current. Accessed 2026-11-26.
- [OWASP A05:2025 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Version: 2025. Accessed 2026-11-26.
- [CWE-643: Improper Neutralization of Data within XPath Expressions](https://cwe.mitre.org/data/definitions/643.html) — MITRE. Version: current. Accessed 2026-11-26.
