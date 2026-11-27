---
title: Node.js Documentation
module: References and Resources
category: Platform Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - nodejs
  - javascript
  - runtime
url: https://nodejs.org/docs/latest/api/
related_modules:
  - "07-Web-Security"
  - "08-Penetration-Testing"
  - "11-Identity-and-Access-Management"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# Node.js Documentation

> [!info]+ Key idea
>
> The official Node.js documentation describes the runtime, its built-in modules, and its security model. This note explains how to read the API reference and how to connect it to package management and web security work.

> [!note]+ Two documentation sets
>
> Node.js core is documented at `nodejs.org`. The npm package manager has its own official documentation. Core APIs and package behaviour are separate subjects, and both matter in application security.

## Introduction

Node.js is a JavaScript runtime built on the V8 engine. It runs JavaScript outside a browser and provides built-in modules for files, networking, cryptography, processes, and HTTP. It is widely used for web services, command-line tools, and security tooling.

The official documentation at `nodejs.org/docs/latest/api/` was fetched successfully on 2026-11-27. It covers the runtime API in detail. A learner uses it to look up a function signature, understand an event, or check a security warning. The documentation also explains the module system and how built-in modules differ from installed packages.

For cybersecurity study, the most useful pages are the crypto module, the HTTP and HTTPS modules, the process module, the buffer module, and the security policy page. These explain how to handle secrets, serve requests, and avoid unsafe patterns.

## Reference record

| Field | Value |
|---|---|
| Official organization | Node.js project and OpenJS Foundation |
| Documentation name | Node.js API documentation and guides |
| Official URL | https://nodejs.org/docs/latest/api/ |
| Purpose | Document the runtime, built-in modules, events, error handling, and security model |
| Main sections | Getting started, guides, API reference, modules, addons, security policy, deprecations, changelog |
| Important technical topics | Crypto, HTTP, HTTPS, streams, buffers, process, events, modules, dependency management |
| Version information | `latest` tracks the current release; version-specific paths are available for reproducible study |
| Target audience | JavaScript developers, web security learners, tool builders |
| Recommended starting point | Getting started guide, then the API page for the module you are using |
| Related vault modules | `07-Web-Security`, `08-Penetration-Testing`, `11-Identity-and-Access-Management`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Fast release cycle; npm is documented separately; the runtime cannot secure a poorly designed application |
| Last verified | 2026-11-27 |

## Main sections

### Getting started and guides

The getting started pages introduce installation, a first script, and the module system. Guides explain subjects such as debugging, testing, and deploying. A beginner should read these before the reference, because the reference assumes familiarity with events and modules.

### API reference

The API reference is organized by module. Each module page begins with a short description and a stability index. The stability index matters. A module marked experimental may change behaviour between releases. A learner should avoid experimental APIs in a lab exercise that needs to be reproducible.

Each function entry gives syntax, parameters, a return value, and notes. Many pages include examples. Examples are illustrative and should be adapted to your own lab. Do not paste a credential or a token into an example file.

### Security policy and deprecations

The security policy page explains how security issues are reported and fixed. The deprecation pages list APIs that are being retired. Both are useful for planning. A learner who writes a script today should avoid an API scheduled for removal.

### Changelog

The changelog lists changes by release. It is the place to check when a behaviour changed. A script that works on one version may fail on another because a default changed.

## Important technical topics

### Crypto module

The crypto module documents hashing, key generation, signing, encryption, and random value generation. The documentation states which algorithms are supported and gives parameters. A learner should read the notes about secure random values before using them in a token or a nonce.

Pair this material with `[[OpenSSL-Documentation]]` and `04-Cryptography`. Node.js exposes cryptographic operations through a JavaScript interface, but the underlying principles are the same.

### HTTP and HTTPS modules

The HTTP and HTTPS modules document how to create servers and clients. The examples are small and clear. A learner can build a local server and inspect its responses with a proxy. The security lesson is to understand headers, request handling, and error responses rather than to trust a framework default.

### Streams and buffers

Streams process data incrementally. Buffers hold binary data. A learner who parses logs or network data will meet both. The documentation explains the event model and the difference between string and buffer handling.

### Process and environment

The process module exposes environment variables and command-line arguments. Security work often uses environment variables for configuration. The documentation explains how to read them. Never hardcode a secret in a script. Use an environment variable and keep it out of version control.

### Modules and dependencies

The documentation explains built-in modules and the module resolution rules. npm has its own documentation. Dependency security is a major topic. A learner should check package provenance and avoid installing unknown packages in a lab.

```javascript
const crypto = require("node:crypto");

const token = crypto.randomBytes(16).toString("hex");
console.log(token);
```

This small example uses only a built-in module and generates a random value for a local lab. It contacts no network and stores no secret. Its purpose is to show documented API usage. A real authentication token requires a stronger design, including storage and rotation rules that are outside this note.

## Navigating the documentation

The following diagram shows a route from a task to a verified API detail.

```mermaid
flowchart TD
  A["Task in a lab"] --> B["Identify the built-in module"]
  B --> C["Open the API reference page"]
  C --> D["Check stability and version"]
  D --> E["Read parameters and notes"]
  E --> F["Write a small script"]
  F --> G["Run in an isolated lab"]
  G --> H["Record runtime version"]
```

The stability check is placed early. An experimental API may change. The final step records the runtime version, which makes the exercise reproducible.

A practical sequence for a learner building a local HTTP server looks like this. Open the getting started guide. Open the HTTP module reference. Read the server creation example. Write a small script that returns a fixed response. Inspect the response with a browser or a proxy. Record the runtime version.

```text
https://nodejs.org/docs/latest/api/
https://nodejs.org/docs/latest/api/crypto.html
https://nodejs.org/docs/latest/api/http.html
```

The `latest` path changes with releases. For a durable note, use a version-specific path and record the version.

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| Getting started | Installation and first script | Learning the runtime |
| Crypto API | Hash, sign, encrypt, random values | Cryptography labs |
| HTTP and HTTPS API | Server and client behaviour | Web labs |
| Streams API | Incremental data processing | Log parsing |
| Process API | Environment and arguments | Configuration handling |
| Security policy | Reporting and fix process | Security awareness |
| Deprecations | Retiring APIs | Planning stable scripts |

## Practical example

A learner wants to confirm how a local server handles an unknown path. Open the HTTP module reference. Read the server example. Write a small script that returns a response for all requests. Use a browser to request a path that does not exist. Record the response. No output is fabricated here, because it depends on the script you write.

```text
1. Read the HTTP module reference
2. Write a minimal server script
3. Run it only on the local machine
4. Request two paths
5. Record the observed responses
```

Keep the server bound to the local interface. Do not expose a lab server to a public network.

## Target audience and prerequisites

The getting started pages suit learners with basic JavaScript knowledge. The API reference suits developers who already understand events and callbacks. Security learners should know basic web concepts before reading the HTTP module.

## Reliability and limitations

The Node.js documentation is a primary source maintained by the project. It is accurate for the version it describes. The main limitation is speed of change. Defaults and APIs shift between releases. Record the version in every lab note.

The documentation does not cover npm packages. A package may have its own vulnerabilities and its own update policy. Dependency review is a separate skill. Use the OWASP supply chain material in `[[OWASP-Documentation]]` as a starting point.

## Recommended starting point

Read the getting started guide. Then open the crypto and HTTP module pages and read the first two sections of each. Write one small script using a built-in module. Record the runtime version. That routine establishes both the documentation habit and the version habit.

For web security work, continue with `[[OWASP-Documentation]]` and a proxy tool. For identity work, read the crypto module and then the OAuth material in `[[RFC-Index]]`.

## Related vault notes

- [[Python-Documentation]] — an alternative language for security automation.
- [[React-Documentation]] — the front-end library often paired with a Node.js service.
- [[OWASP-Documentation]] — risk guidance for applications built with Node.js.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `07-Web-Security/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Does Node.js include a web server? It provides HTTP modules for building one. Production applications usually add a framework and a reverse proxy. The documentation covers the built-in modules, not those external choices.

Where is npm documented? On the npm official documentation site, which is separate from the Node.js API reference.

Why does a documented example fail on my machine? Check the runtime version and the stability index. An example written for a newer release may use an API that your version does not have.

## Common mistakes

The first mistake is reading the `latest` documentation while running an older runtime. An API may be missing or behave differently. Check the installed version before looking up a function. Use a version-specific path for a durable note.

The second mistake is ignoring the stability index. A module marked experimental may change without notice. A lab exercise that must be repeatable should avoid experimental APIs unless the exercise is specifically about them.

The third mistake is confusing core modules with installed packages. Core modules are documented on the Node.js site. Packages have their own documentation and their own update policy. Dependency security is a separate review task.

The fourth mistake is placing a credential in source code. Environment variables are documented in the process module. Use them for configuration and keep them out of version control. Synthetic values are enough for a lab.

## Practice plan

A steady routine connects documentation to working code. Read one getting started page. Open the API page for one core module. Write a small script using that module. Run it in the lab. Read the error messages and compare them with the documented error section. Record the runtime version.

For security work, use this order. Start with the process module to understand configuration. Move to the crypto module for hashing and random values. Then read the streams and buffer pages. Finish with the HTTP and HTTPS pages. Each step introduces a concept used by the next.

Pair the HTTP work with `[[OWASP-Documentation]]`. The runtime documentation explains how to create a server. OWASP material explains what can go wrong in a web application. A learner needs both sources to build and test safely.

Keep lab servers bound to the local interface. Do not expose a practice application to a public network. Stop the process when the exercise ends.

## Deep dive: core modules and their documentation

### The crypto page

The crypto module page is organised by function groups. Hashing, key generation, signing, encryption, and random values each have a section. A learner should read the stability note and the security notes before using a function. The documentation states which algorithms are available and how parameters are formatted.

Pair this page with `[[OpenSSL-Documentation]]`. Node.js exposes operations through a JavaScript interface. The toolkit documentation explains the same operations at the command line. Understanding one helps with the other.

### The HTTP and HTTPS pages

The HTTP page documents server creation, request handling, headers, and responses. The HTTPS page adds transport encryption. Examples are short and can be run locally. A learner should inspect the response with a browser or proxy and compare it with the documented behaviour.

The documentation does not define application security. Use `[[OWASP-Documentation]]` for risk categories. A local server exercise becomes a security lesson when you ask how a header or a parameter could be abused.

### Streams and buffers

Streams process data in pieces. Buffers hold raw bytes. The documentation explains the event model and the difference between string and buffer handling. A learner parsing logs or network data will use both. Reading the event list before writing code prevents mistakes about when data is available.

### Process and configuration

The process page documents environment variables and arguments. This is the documented way to supply configuration without hardcoding values. A learner should use synthetic values and keep them out of committed files. The security considerations in `[[OWASP-Documentation]]` explain why configuration disclosure matters in real applications.

The changelog and deprecation pages complete the picture. A script that works today may rely on a behaviour scheduled for removal. Check those pages before building a lab exercise that you intend to repeat.

## Questions learners ask

Does Node.js include a web server? It provides HTTP modules for building one. Production applications usually add a framework and a reverse proxy. The documentation covers the built-in modules, not those external choices.

Where is npm documented? On the npm official documentation site, which is separate from the Node.js API reference. Dependency review is a separate skill from runtime review.

Why does a documented example fail? Check the runtime version and the stability index. An example written for a newer release may use an API your version does not have. The changelog explains many such differences.

Can I use Node.js for security tooling? Yes. The crypto, process, and stream modules support many lab scripts. Keep inputs synthetic and avoid experimental APIs in exercises you intend to repeat.

## Verification record

The API documentation root was reached on 2026-11-27. The fetch returned the documentation index at the address recorded in the frontmatter. No version number is asserted for the runtime itself, because the documentation describes the current release and a learner must check the local installation.

Verification in this note means the official address was reached. It does not mean every API page was rechecked line by line. A learner who relies on a specific behaviour should open the page and confirm it for their version. Record the runtime version and the page title in your notes.

The documentation does not include npm package documentation. Package behaviour and package security belong to a separate review. This distinction is recorded here to prevent a learner from assuming that the runtime reference covers every installed dependency.

## References

- [Node.js API documentation](https://nodejs.org/docs/latest/api/) — Node.js project. Accessed 2026-11-27.
