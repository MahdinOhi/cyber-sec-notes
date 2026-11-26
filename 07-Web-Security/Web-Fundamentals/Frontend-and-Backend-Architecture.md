---
title: Frontend and Backend Architecture
aliases:
  - Frontend and Backend Separation
  - Client and Server Tiers
tags:
  - web-security
  - web-fundamentals
  - architecture
  - frontend
  - backend
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Frontend and Backend Architecture

> [!info]+ Key idea
>
> The frontend is the part of a web application that runs in the user's browser. The backend is the part that runs on servers. They communicate over HTTP, and the boundary between them is a trust boundary because the frontend is under the user's control while the backend must enforce security rules.

## 1. Introduction and Fundamentals

A modern web application is split into two broad parts. The frontend, also called the client tier, is the code that the browser downloads and executes. It includes HTML (HyperText Markup Language, the language that structures a page), CSS (Cascading Style Sheets, the language that styles a page), and JavaScript (the programming language that adds behavior). The backend, also called the server tier, is the code that runs on a server the organization controls. It stores data, enforces rules, and responds to requests.

The split exists for practical reasons. The frontend provides a rich interactive experience without a full page reload for every action. The backend keeps secrets and data in a controlled environment. A browser cannot be trusted to store a password hash or to decide whether a user may see another user's record, because the user controls the browser. The backend must make those decisions.

The communication between the two parts uses HTTP requests and responses, usually formatted as JSON (JavaScript Object Notation, a lightweight text format for structured data). A user clicks a button, JavaScript sends a request, the backend checks the request, and it returns data. The frontend then updates the page.

This separation creates the most important rule in web security: never trust the frontend. Any check performed only in JavaScript can be removed or bypassed by a user with browser developer tools. Validation and authorization must be repeated on the backend.

Key terms include client (a program that requests a service), server (a program that provides a service), API (Application Programming Interface, a defined way for programs to talk), endpoint (a specific URL that accepts requests), and trust boundary (a place where data passes from one level of trust to another).

## 2. Architecture of the Split

The following diagram shows the flow from a user action to a data change.

```mermaid
flowchart TD
  A["User clicks a button"] --> B["React component handles event"]
  B --> C["JavaScript sends HTTPS request"]
  C --> D["Express.js route receives request"]
  D --> E["Middleware authenticates and validates"]
  E --> F["Business logic reads or writes data"]
  F --> G["Database stores the result"]
  G --> H["Backend returns JSON response"]
  H --> I["React updates the page"]
```

In the diagram, the frontend handles the click and sends a request. The backend receives it, runs middleware that authenticates and validates, applies business logic, and reads or writes a database. The response travels back and the frontend updates the view. Notice that the security checks sit on the backend side of the boundary. A user can skip the frontend entirely and send a request directly, so those checks must exist there.

### 2.1 What the Frontend Owns

The frontend owns presentation and interaction. It decides what to display, how to animate, and when to send requests. It may perform validation to give quick feedback, such as showing that an email address looks malformed. That validation improves user experience but provides no security, because a user can bypass it.

The frontend also holds state in the browser. State includes the current user's name, a list of items, and a token that identifies the session. Anything stored in the browser can be read or modified by a user who controls that browser, so sensitive decisions cannot depend on it.

### 2.2 What the Backend Owns

The backend owns data and rules. It authenticates users, authorizes actions, validates input, writes to the database, and produces audit logs. It must treat every request as hostile, even one that appears to come from its own frontend. An attacker can replay, modify, or forge requests.

## 3. Technical Internals

### 3.1 Request and Response Shape

A typical frontend request contains a method such as POST, a path such as `/api/orders`, headers such as `Content-Type` and `Authorization`, and a JSON body. The backend parses each part. The path identifies the resource, the method describes the action, the headers carry metadata, and the body carries data.

A typical response contains a status code, headers, and a JSON body. A 200 status means success. A 400 status means the request was malformed. A 401 status means authentication is missing. A 403 status means the user is authenticated but not allowed. A 500 status means the server failed.

### 3.2 Rendering Strategies

In client-side rendering, the server sends an empty HTML shell and JavaScript builds the page in the browser. React is a JavaScript library for building such interfaces. In server-side rendering, the server builds the HTML for each request. Both approaches are examined in `[[Server-Side-and-Client-Side-Rendering]]`. The security boundary is the same in either case; only the location of HTML generation changes.

### 3.3 State and Sessions

The backend identifies a returning user with a session identifier or a token. A session identifier is usually stored in a cookie. A token is usually stored in browser storage and sent in a header. Neither is secret from the user; the security comes from the backend verifying it on every request. Session security is covered in `[[Authentication-and-Authorization-Layers]]`.

### 3.4 Trust Boundaries in the Split

There are at least four boundaries. The user interacts with the frontend at the first boundary. The frontend crosses to the backend over the network at the second. The backend crosses to the database at the third. The backend crosses to external services at the fourth. Each boundary needs its own controls: input validation at the first, TLS and authentication at the second, parameterized queries at the third, and allowlists at the fourth.

## 4. Security Analysis

### 4.1 Threat Model

The attacker controls the frontend. They can edit JavaScript, change request bodies, add headers, and replay requests. They can also run automated scripts against the backend without using the frontend at all. Therefore any rule enforced only in the client is not a security control.

### 4.2 Common Vulnerabilities

Cross-site scripting, abbreviated XSS, occurs when untrusted data is inserted into a page and executed as script. It is a frontend problem with backend causes, because the backend often supplies the data. Cross-site request forgery, abbreviated CSRF, occurs when a browser sends a request with the user's cookies without the user's intent. Injection occurs when the backend treats request data as code, such as in a database query.

### 4.3 Detection and Prevention

Detection includes reviewing network traffic in browser developer tools and testing the backend directly with a tool such as curl. Prevention follows from the boundary model: validate on the backend, encode output for the browser context, use cookies with Secure and SameSite attributes, and enforce object-level authorization on every request.

## 5. Practical Implementation

### 5.1 A React Component That Sends a Request

React is a JavaScript library from Meta for building user interfaces. The following component loads a list of items from an API.

```jsx
import { useEffect, useState } from 'react';

function Items() {
  const [items, setItems] = useState([]);

  useEffect(() => {
    fetch('/api/items', { credentials: 'same-origin' })
      .then(response => {
        if (!response.ok) throw new Error('request failed');
        return response.json();
      })
      .then(setItems)
      .catch(() => setItems([]));
  }, []);

  return <ul>{items.map(item => <li key={item.id}>{item.name}</li>)}</ul>;
}
```

Purpose: fetch data from a backend endpoint and render it. `useState` holds the list. `useEffect` runs the fetch after the component mounts. `fetch` sends a GET request, and `credentials: 'same-origin'` includes cookies for the same site. The `ok` check handles HTTP errors. React renders each item as a list element. Dependencies: React 18 or newer. Expected behavior: the page displays a list. Security implication: the component trusts the server response, so the backend must encode data before it is inserted into HTML. Common error: rendering raw HTML with `dangerouslySetInnerHTML`, which creates an XSS risk. Verification: inspect the request and response in the Network tab.

### 5.2 An Express.js Backend Endpoint

Express.js is a minimal web framework for Node.js. The following endpoint returns the same list.

```javascript
const express = require('express');
const app = express();

app.use(express.json());

app.get('/api/items', (req, res) => {
  if (!req.session || !req.session.userId) {
    return res.status(401).json({ error: 'authentication required' });
  }
  res.json([{ id: 1, name: 'Sample item' }]);
});
```

Purpose: return a JSON list only to an authenticated user. `express.json()` parses a JSON request body. The route checks the session before responding. `res.status(401)` returns an authentication error. Dependencies: Express.js 4.x and a session middleware. Expected output is a JSON array for an authenticated request. Security implication: the check runs on the server, so a user cannot skip it by editing frontend code. Common error: relying on a hidden field from the frontend as proof of identity. Verification: call the endpoint with curl without a session cookie and confirm the 401 response.

### 5.3 A Django View for the Same Resource

Django is a Python web framework that includes an ORM (Object-Relational Mapper, a tool that maps database rows to Python objects). The following view enforces the same rule.

```python
from django.http import JsonResponse
from django.contrib.auth.decorators import login_required

@login_required
def items(request):
    return JsonResponse([{"id": 1, "name": "Sample item"}], safe=False)
```

Purpose: require authentication and return JSON. The `login_required` decorator redirects or rejects unauthenticated users. `JsonResponse` builds the response. `safe=False` allows a list at the top level, which newer Django versions permit explicitly. Dependencies: Django 4.x or 5.x with authentication enabled. Expected output is a JSON array. Security implication: the decorator enforces the rule at the server. Common error: returning data before the decorator runs because of incorrect route order. Verification: request the view without a session and confirm rejection.

### 5.4 A Vulnerable and Secure Frontend Rendering Choice

The vulnerable React example inserts raw HTML from the server.

```jsx
<div dangerouslySetInnerHTML={{ __html: item.name }} />
```

The secure example renders the string as text.

```jsx
<div>{item.name}</div>
```

Purpose: show how a frontend choice changes XSS risk. `dangerouslySetInnerHTML` tells React to insert the string as markup, so a value containing a script tag can execute. Normal JSX interpolation escapes the value. Dependencies: React. Security implication: prefer text rendering and sanitize only when rich HTML is truly required. Common error: assuming server validation makes raw HTML safe. Verification: set `item.name` to a harmless test string containing angle brackets and confirm it displays as text.

## 6. Advanced Topics

### 6.1 Backend for Frontend

A Backend for Frontend, abbreviated BFF, is a dedicated server layer that shapes responses for one client application. It reduces the amount of data sent to a mobile device and keeps client-specific logic off the shared backend. It also adds another trust boundary. The pattern is covered in `[[Backend-for-Frontend]]`.

### 6.2 API Gateways

An API gateway sits in front of backend services and handles authentication, rate limiting, and routing. It centralizes cross-cutting concerns but must not be the only place authorization occurs. Individual services still enforce object-level rules.

### 6.3 Moving Logic to the Edge

Some frameworks run code at edge locations close to users. This reduces latency but spreads execution across many sites. Secrets and data still belong in a controlled backend, so edge code should stay stateless and limited to presentation or simple checks.

## 7. Common Mistakes and Misconceptions

Believing frontend validation is a security control is the most common mistake. It is a usability feature only.

Assuming requests come from your own frontend is wrong. Attackers send requests directly.

Storing secrets in frontend code is a serious error. Anything shipped to the browser is public.

Treating JSON as inherently safe is incorrect. JSON data can still contain strings that become dangerous when inserted into HTML or executed by a sink.

## 8. Worked Example: Tracing One Request

### 8.1 The Scenario

A user submits a form to change a display name. The React component sends a PATCH request with a JSON body. The Express.js backend checks the session, validates the length, updates the database, and returns the new value.

### 8.2 The Secure Express Route

```javascript
app.patch('/api/profile', (req, res) => {
  const name = req.body && req.body.name;
  if (typeof name !== 'string' || name.length > 80 || name.length === 0) {
    return res.status(400).json({ error: 'invalid name' });
  }
  if (!req.session || !req.session.userId) {
    return res.status(401).json({ error: 'authentication required' });
  }
  req.db.updateName(req.session.userId, name);
  return res.json({ name });
});
```

Purpose: validate input and enforce authentication before changing data. The type and length checks reject malformed values. The session check identifies the user. The update uses the session user, not an identifier from the body. Dependencies: Express.js, session middleware, and a database wrapper. Expected behavior: a valid request returns the new name; an invalid one returns 400. Security implication: trusting an identifier from the body would allow a user to change another user's profile. Common error: checking authentication after writing data. Verification: send a request with a body containing someone else's user id and confirm it is ignored.

### 8.3 Mapping the Boundaries

| Step | Boundary | Control |
|---|---|---|
| User types a name | User to frontend | Client-side length hint |
| React sends PATCH | Frontend to backend | TLS, session cookie |
| Express parses body | Backend input | Type and length validation |
| Express identifies user | Backend authorization | Session-based identity |
| Database update | Backend to data layer | Parameterized statement |
| JSON response | Backend to frontend | Text rendering in React |

The table shows that each crossing has a control. A missing control at any step becomes a finding in review.

> [!important]+ Revalidate at every hop
>
> A value that was valid in the browser can be changed in transit. The backend repeats validation because it is the last trusted point before data is stored.

## 9. Summary

The frontend runs in the browser and handles presentation. The backend runs on a controlled server and owns data and rules. They communicate over HTTP, and the boundary between them is a trust boundary. The frontend can validate for usability, but only the backend can enforce security. React, Express.js, and Django examples show the same rule implemented in different stacks. Tracing one request across the boundaries reveals the controls that must exist at each hop.

## References

- [React documentation](https://react.dev/learn) — Meta Platforms. Accessed 2026-11-26.
- [Express.js documentation](https://expressjs.com/en/4x/api.html) — Express.js. Accessed 2026-11-26.
- [Django documentation](https://docs.djangoproject.com/en/5.2/) — Django Software Foundation. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. 2022. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs: Client-side web APIs](https://developer.mozilla.org/en-US/docs/Web/API) — Mozilla. Accessed 2026-11-26.
