---
title: Web Application Architecture
aliases:
  - Web-Application-Architecture
  - Web App Architecture
tags:
  - web-security
  - architecture
  - web
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Web Application Architecture

> [!info]+ Key idea
>
> A web application is several layers working together: a browser, a web server, application code, and a data store. Knowing which layer produced a response or handled a parameter lets a tester interpret evidence correctly instead of guessing.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Why architecture matters to a tester

A proxy shows messages, not architecture. When a response changes, the tester must decide whether the change came from a reverse proxy, a framework, application logic, a database, or a cache. That decision determines what the finding means and how to report it. Architecture also explains why some requests never reach the application: a content delivery network or a web application firewall may answer first.

This note describes the common layers and the request path through them. The theory of each component belongs in `01-Networking-Fundamentals/` and `06-Operating-System-Security/`. The vulnerability classes are in `07-Web-Security/ (see 07-Web-Security/README.md)`.

> [!note]+ Keep model and reality separate
>
> Diagrams show an idealised design. Real applications combine layers, skip layers, or put several on one machine. A lab application such as DVWA or Juice Shop may run everything in one process, but the same request path still applies.

## The layers

Most web applications can be described with four layers.

The client layer is usually a browser. It renders HTML, runs JavaScript, stores cookies, and decides what requests to make. It is untrusted from the application's point of view, because a tester can change anything it sends.

The web server layer receives connections and handles HTTP. It may also terminate TLS, serve static files, compress responses, and route requests. Examples include nginx, Apache HTTP Server, and the built in servers used by lab applications.

The application layer contains the business logic. It reads parameters, talks to storage, enforces authentication and authorization, and builds responses. It may be written in Python, Java, PHP, Node.js, Ruby, Go, or another language, and it usually runs through a framework.

The data layer stores information. It is commonly a relational database such as SQLite, MySQL, or PostgreSQL, but may be a document store, a cache, or a search index.

The diagram below shows the path.

```mermaid
flowchart TD
    A["Browser and client JavaScript"] --> B["Reverse proxy or load balancer"]
    B --> C["Web server and TLS termination"]
    C --> D["Application framework and logic"]
    D --> E["Database or other data store"]
    E --> D
    D --> C
    C --> B
    B --> A
```

Each arrow is a place where data can be transformed. A header may be added or removed, a URL may be rewritten, a parameter may be parsed differently, and a response may be cached. When a test result is surprising, ask which arrow changed the message.

## The request path in detail

When a user clicks a link, the browser builds a request. It adds headers such as Host, Cookie, User-Agent, and Accept. If a proxy is configured, the request goes to the proxy first. The proxy may pause it for editing, then forward it to the destination.

At the web server, the connection may be decrypted if TLS was used. The server decides whether to serve a static file or pass the request to the application. A reverse proxy in front may rewrite the path, add headers such as X-Forwarded-For, or apply access rules.

The application framework parses the request into objects. Routes map the path and method to a function. Middleware may check authentication, validate input, or attach a session. The function reads parameters and performs the requested action, often with one or more database queries.

The database returns rows, which the application turns into a response. The response passes back through the framework, the web server, and any proxy. Headers such as Set-Cookie and Content-Security-Policy are added along the way. The browser finally renders it.

## Mapping architecture with Burp

A tester maps architecture by observing responses and headers.

1. Read the Server and X-Powered-By headers, while remembering that they may be misleading.
2. Look at Set-Cookie names, which often identify a framework or language.
3. Note how URLs are structured, since clean paths suggest a routing framework.
4. Observe error pages, which may reveal a stack trace or a template engine.
5. Compare responses to static files and dynamic pages to identify caching.
6. Use match and replace to add a forwarding header and see whether behaviour changes.

How the request moves through Burp is useful here. Because the proxy sees the message before the server transforms it and again on the way back, a tester can compare input and output. If you add a header in the intercept view and the application's response changes, some layer read that header.

> [!warning]+ Lab only
>
> Use a local intentionally vulnerable application such as DVWA or Juice Shop running on an isolated network. Do not probe the architecture of systems you do not own. Header fiddling against a third party can breach acceptable use rules even without exploitation.

## Practical observation commands

Curl reveals some architecture signals.

```bash
# Show response headers and look for server or framework hints
curl -I http://127.0.0.1:8080/

# Request a known static file and compare headers
curl -I http://127.0.0.1:8080/static/style.css

# Send an OPTIONS request to see what a framework reports
curl -i -X OPTIONS http://127.0.0.1:8080/api/items
```

The `-I` flag prints headers only. Differences between the dynamic page and the static file, such as caching headers, reveal where optimisation happens. The OPTIONS response may reveal framework behaviour. All targets are local lab addresses.

## Deployment models

Architecture changes with deployment.

A monolithic application puts the web server, logic, and database access in one deployable unit. It is common in older applications and in many lab targets. A single request moves through components inside one process, so a tester sees fewer network boundaries.

A three tier deployment separates the web server, application server, and database onto different hosts. Traffic between tiers may not pass through Burp unless the proxy is configured for those connections. This matters because a finding may depend on a header added between tiers.

A microservices design splits functionality into small services that call each other over HTTP or a message bus. An external request may trigger a chain of internal requests. A tester sees only the entry point, while logs inside the lab reveal the rest.

A serverless design runs functions on demand. There may be no persistent application server, and cold start timing can confuse response time comparisons.

A content delivery network or reverse proxy sits in front of everything. It may cache responses, block requests, or terminate TLS. In a local lab this layer is usually absent, which is one reason lab results differ from production.

## Historical evolution

Early web applications were static files served by a single process. The Common Gateway Interface allowed a server to run a program per request, which introduced the application layer. Frameworks such as Rails, Django, and Spring standardised routing, templates, and database access, adding middleware layers. Single page applications moved rendering to the browser and exposed JSON APIs. Container orchestration and serverless models then changed deployment without changing the basic request path.

Understanding this history helps a tester recognise patterns. A path such as `/index.php?page=` suggests an older application with file inclusion risks. A path such as `/api/v1/users/42` suggests a framework with route parameters. A page that returns an empty HTML shell with script tags suggests a single page application whose data arrives through separate API calls.

## Worked example: following one request

Imagine a lab application with a login form. The browser sends a POST request to `/login`. Burp intercepts it, the tester changes the password field, and forwards it.

The reverse proxy, if present, forwards the request unchanged. The web server decrypts TLS and passes the request to the application framework. The framework parses the form body and applies middleware that checks a CSRF token. The login function queries the database for the username. The database returns a stored hash, the application verifies it, and creates a session record.

The application then builds a response. It sends a 302 status, a Location header pointing to the dashboard, and a Set-Cookie header with the new token. The web server may compress the response and add a Server header. The reverse proxy may add a caching header. Burp records the complete response, and the browser follows the redirect with the new cookie.

A tester who observes only the final dashboard sees none of this. A tester who reads HTTP history sees the 302 and the Set-Cookie, and can explain exactly where the session was created.

## Security analysis

Each layer has its own trust assumptions and failure modes.

The client layer cannot keep secrets. Any validation implemented only in JavaScript can be bypassed with a proxy. This is why client side checks must be repeated on the server.

The web server layer can be misconfigured. Directory listing, outdated versions, and permissive methods are typical findings. Strict transport and security headers are usually set here or in the framework.

The application layer is where most vulnerabilities live. Injection, broken access control, and insecure deserialisation all arise from mistakes in handling untrusted input.

The data layer can amplify damage. An injection that reaches a database may read or modify many records. Least privilege accounts and parameterised queries reduce the impact.

Detection and remediation belong with the specific vulnerability classes in `07-Web-Security/`. The architecture note provides the map that makes those findings intelligible.

## Edition specific capabilities

Burp Suite Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, and Sequencer, which are enough to observe and test every layer reachable from the browser. Automatic crawling to build a full site map is a Professional capability according to the official edition comparison. The global search function and the web vulnerability scanner are also Pro only. A Community user should map the application by browsing manually and by reading HTTP history.

## Advanced topics

An application programming interface changes the observable surface. Instead of HTML pages, the tester sees JSON documents and numeric status codes. Documentation endpoints such as OpenAPI definitions can reveal the full route list. API testing is covered in [[API-Testing-Burp]].

WebSockets start with an HTTP upgrade and then switch to frames. The initial handshake may carry authentication, and subsequent frames may contain application data. Burp records both in separate histories.

Single page applications make many background requests after the initial page load. A tester must wait for these to complete before assuming a page is idle. Burp's HTTP history often reveals API calls the browser made without any visible navigation.

## Common mistakes

A frequent error is assuming that the Server header identifies the true technology, when it may be changed deliberately. Another is treating a cached response as evidence of application behaviour; add a cache busting parameter or disable cache in the lab browser. A third is assuming that all requests pass through the same path, when static content and API calls may be served by different layers.

## Cleanup

Close lab browser tabs, clear site data, close Repeater tabs, and restore the virtual machine snapshot. Do not leave a lab application bound to a public interface.

## Deployment evolution in detail

The earliest web servers returned static files. A request mapped directly to a path on disk, and the only logic was in the server configuration. The Common Gateway Interface changed this by allowing a server to run a program for each request. That program could read a database and generate HTML, which introduced the application layer and its security problems.

Frameworks then standardised the pieces. Routing mapped paths to functions. Template engines separated presentation from logic. Object relational mappers hid raw SQL behind model objects. Middleware chains handled authentication, logging, and parsing. Each convenience reduced the amount of code a developer wrote but added an implicit layer that a tester must understand when interpreting a response.

Single page applications moved much of the rendering to the browser. The server became primarily an API returning JSON. A tester now sees two surfaces: the static files that bootstrap the application and the API calls that supply data. Many vulnerabilities live in the API rather than in the visible page.

Containers and serverless platforms changed where code runs but not the request path. A function may start on demand, which makes timing comparisons less reliable because of cold starts. A tester should note the deployment style before interpreting a delay as a blind vulnerability.

## A layered diagnosis exercise

A beginner can learn to attribute responses to layers with a short lab exercise.

First, request a static file such as a stylesheet and record the headers. Static responses often carry different caching headers from dynamic pages, and the Server header may differ if a separate component serves them.

Second, request a dynamic page and compare. The presence of Set-Cookie or a session related header usually means application logic ran.

Third, request a path that does not exist and read the error page. A default server error page points to the web server layer. A custom styled page with application branding points to the framework. A stack trace reveals the language and possibly the file structure.

Fourth, change a parameter to an unexpected value and observe the error. A validation message written in the application's style means the application layer parsed the input. A generic 400 from the server means the request may have been rejected before reaching application code.

This exercise teaches the tester to ask which layer produced a response, which is the practical value of architecture knowledge.

## Trust boundaries

A trust boundary is a place where data passes from a component that controls it to one that does not. The browser to server boundary is the most obvious. Everything arriving from the browser is untrusted, including headers that look internal.

A reverse proxy to application boundary is another. If the proxy adds a trusted header, the application should only accept it from the proxy address, not from a client. A tester who can add that header directly demonstrates why the rule matters.

The application to database boundary is the third. Data leaving the application for a query must be parameterised, and data returning must be treated carefully before display.

Mapping these boundaries helps a tester choose the right test for each parameter and explains why the same value may be safe in one context and dangerous in another.

## Limitations of the model

The four layer diagram is a simplification. A small lab application may run every layer in one process. A large system may have many instances of each layer, each with its own configuration. A content delivery network may answer before any of them.

The tester should treat the diagram as a set of questions rather than a literal map. When a result is surprising, ask which layer could have produced it and then look for evidence in headers, error pages, and timing. That habit is more useful than memorising a particular architecture.

## Where to go next

Read [[Attack-Surface-Mapping]], [[Web-Security-Testing-Methodology]], [[Proxy-Burp]], and [[API-Testing-Burp]]. Vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy: How web applications work](https://portswigger.net/web-security/how-web-applications-work) — PortSwigger, current. Accessed 2026-11-25.
- [Burp testing workflow: mapping the website](https://portswigger.net/burp/documentation/desktop/testing-workflow/mapping) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [MDN Web Docs: How the web works](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/How_does_the_Internet_work) — Mozilla, current. Accessed 2026-11-25.
- [OWASP Architecture Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Application_Architecture_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
