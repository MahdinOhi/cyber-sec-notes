---
title: React Documentation
module: References and Resources
category: Platform Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - react
  - frontend
  - javascript
url: https://react.dev/
related_modules:
  - "07-Web-Security"
  - "11-Identity-and-Access-Management"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# React Documentation

> [!info]+ Key idea
>
> The official React documentation at `react.dev` teaches component-based user interfaces and documents the library's APIs. This note explains how to navigate it and how to connect front-end behaviour to web security study.

> [!note]+ Site migration
>
> The older documentation host `legacy.reactjs.org` redirected to `react.dev/learn` during a direct fetch on 2026-11-27. Use `react.dev` as the official source and record the final address when you follow an old link.

## Introduction

React is a JavaScript library for building user interfaces from components. A component is a reusable piece of interface that describes what should appear for a given set of data. React keeps the interface in sync with data by re-rendering components when that data changes.

The official documentation is published at `react.dev`. It was fetched successfully on 2026-11-27. The site is organized around learning and reference. The learning section teaches concepts in a guided sequence. The reference section documents APIs precisely. There is also a section that addresses common decisions and pitfalls.

For cybersecurity study, React matters because many web applications use it on the client side. Understanding how a component renders data helps a learner reason about cross-site scripting, data exposure, and token handling. The documentation explains the library behaviour. OWASP material in `[[OWASP-Documentation]]` explains the risks.

## Reference record

| Field | Value |
|---|---|
| Official organization | React maintainers and the React open-source project |
| Documentation name | React documentation |
| Official URL | https://react.dev/ |
| Purpose | Teach React concepts and document component, hook, and API behaviour |
| Main sections | Learn, Reference, API, Hooks, Components, Common mistakes, Escape hatches |
| Important technical topics | Components, props, state, hooks, rendering, effects, forms, context, data fetching |
| Version information | The site documents the current stable release; the legacy host redirects to the current site |
| Target audience | Front-end developers, web security learners, full-stack engineers |
| Recommended starting point | The Learn section, then the reference page for the hook or component you are using |
| Related vault modules | `07-Web-Security`, `11-Identity-and-Access-Management`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Client-side library only; does not secure an application by itself; older links redirect |
| Last verified | 2026-11-27 |

## Main sections

### Learn

The Learn section is a guided course. It introduces components, props, state, conditional rendering, lists, forms, and effects. It is written for a reader with basic JavaScript knowledge. A learner can work through it without setting up a complex project because many examples are small and run in the browser.

The section also teaches how to think about data flow. Data moves from a parent component to a child through props. State belongs to the component that owns it. This model matters for security because it determines where sensitive values live in the browser.

### Reference

The reference section documents APIs. It covers hooks such as state, effect, context, and memo, plus built-in components and directives. Each page gives syntax, parameters, behaviour, and caveats. The caveats are important because they describe situations where the API behaves unexpectedly.

### Components and Hooks

These sections provide detailed pages for individual APIs. A learner should open them when a specific question appears, such as how an effect runs or how a form submits. Reading them cover to cover is inefficient.

### Escape hatches and common pitfalls

The site includes pages about situations where the normal model is not enough. It also describes common mistakes. These pages are valuable for a learner because they explain why a pattern is discouraged. Security lessons often appear here, for example when a pattern causes stale data or unexpected rendering.

## Important technical topics

### Components and data flow

A component receives data through props and renders an interface. Data flow is one direction by default. A learner should understand this before attempting to reason about where user input appears in the page. If a value is derived from untrusted input, its path through components determines where validation or encoding must happen.

### State and effects

State holds data that changes over time. Effects synchronise a component with an external system such as a network request or a browser API. The documentation explains when effects run and how to clean them up. A security learner should note that any data fetched by an effect is visible to the browser and cannot be treated as secret.

### Forms and user input

The documentation explains controlled inputs and form submission. This topic connects directly to `07-Web-Security`. Input from a form must be validated on the server, even when the client performs checks. A React component can improve the user experience, but the browser can be bypassed.

### Rendering and injection risk

React escapes text by default when rendering values. That reduces one form of cross-site scripting. The documentation also explains cases where a developer can insert raw markup. Those cases require care. The general rule is to avoid raw markup unless the content is trusted and sanitised.

### Authentication in a client application

React does not define authentication. It renders the interface around a session provided by a server. A learner should read the OAuth material in `[[RFC-Index]]` and the identity guidance in `[[NIST-Publications]]` before designing sign-in flows. The documentation for the framework explains rendering, not token security.

## Navigating the documentation

The following diagram shows how to move from a security question to a framework behaviour.

```mermaid
flowchart TD
  A["Question about client behaviour"] --> B["Open the Learn section"]
  B --> C["Find the relevant concept"]
  C --> D["Open the API reference page"]
  D --> E["Check caveats and examples"]
  E --> F["Build a small local page"]
  F --> G["Inspect in a browser"]
  G --> H["Record the version and observation"]
```

The diagram places a browser inspection at the end. Documentation describes intended behaviour. A browser shows what actually happens in your application. Both are needed.

A practical sequence for a learner studying rendering looks like this. Open `react.dev/learn`. Read the section on rendering a value. Open the reference page for the relevant component or hook. Build a small local page that displays synthetic text. Inspect the page source and the rendered output. Record what changed.

```text
https://react.dev/
https://react.dev/learn
https://legacy.reactjs.org/docs/getting-started.html
```

The third address redirects to the current Learn section. It is recorded because older bookmarks and tutorials still point there.

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| `https://react.dev/` | Official entry point | Starting any React task |
| Learn section | Guided concepts | Building a foundation |
| Hooks reference | Exact hook behaviour | Debugging state and effects |
| Components reference | Built-in component behaviour | Rendering questions |
| Common pitfalls | Discouraged patterns | Reviewing a design |
| Legacy host redirect | Proof of site migration | Updating old bookmarks |

## Practical example

A learner wants to confirm how a value containing angle brackets is displayed. Open the Learn section and read the page on rendering values. Build a small local page that displays a synthetic string. View it in a browser and inspect the response. Do not include a real credential or personal data.

```text
1. Read the rendering section
2. Create a synthetic value
3. Render it in a local component
4. Inspect the rendered page
5. Record the observation
```

No specific output is fabricated. The result depends on the code you write. The documentation gives the rule; the browser gives the evidence.

## Target audience and prerequisites

The Learn section suits learners with basic JavaScript. The reference assumes familiarity with components and hooks. A security learner should know what a request, a response, and a cookie are before connecting this material to web security work.

## Reliability and limitations

React documentation is a primary source for the library. Its limitation is scope. It documents the client library, not the server, the build tool, or the hosting environment. A full application uses many other components, each with its own documentation.

The site changed hosts. The legacy address now redirects. A note that cites the old host should be updated. This vault records both addresses so a reader understands the migration.

React does not make an application secure. Safe rendering is one part of a larger design that includes server-side validation, transport security, and correct session handling.

## Recommended starting point

Read the Learn section in order until you understand components, props, state, and effects. Then choose one hook you use often and read its reference page. Build a small local page and inspect it in a browser. This turns an abstract concept into a visible behaviour.

For security work, continue with `[[OWASP-Documentation]]` and a proxy tool. Use an authorized local application only.

## Related vault notes

- [[Node-js-Documentation]] — the runtime commonly used to serve React applications.
- [[OWASP-Documentation]] — risk guidance for client-side web applications.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `07-Web-Security/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Is React a framework? The documentation describes it as a library for user interfaces. It does not define routing, data storage, or server behaviour. Those come from other tools.

Does React prevent cross-site scripting? It escapes rendered text by default. It cannot validate server input or protect a session. Read the OWASP cross-site scripting cheat sheet for the full risk.

Why does an old tutorial link fail? The documentation moved to `react.dev`. Old `legacy.reactjs.org` links redirect to the current site.

## Common mistakes

The first mistake is reading the legacy host as current documentation. It redirects to the current site. Older tutorials may still link to it. Update those links in your notes.

The second mistake is treating client-side checks as security. A form may validate a value in the browser. A tester can send a request directly to the server. Server-side validation is required. The Learn section explains the client behaviour; OWASP material explains the risk.

The third mistake is assuming that rendering escapes everything. Text values are escaped by default. Raw markup is a separate case and requires care. The documentation explains the difference. A learner should check how a value reaches the page before assuming it is safe.

The fourth mistake is placing a secret in client code. Anything shipped to the browser can be read by the user. Authentication tokens and API keys belong on the server. The framework cannot hide them. Read the identity guidance in `[[RFC-Index]]` and `[[NIST-Publications]]` for the design principles.

## Practice plan

A useful cycle starts with one Learn chapter. Read it, then build the small page it describes. Open the reference page for one hook used in that page. Change one value and observe what re-renders. Record the observation and the library version.

For security study, pair each concept with an OWASP topic. Rendering connects to cross-site scripting. Form handling connects to input validation. Data fetching connects to authorization, because the server must decide what data to return. This pairing turns a front-end exercise into a security lesson.

Use a dedicated browser profile for lab applications that include testing tools. Do not reuse a profile that holds personal accounts. Keep all data synthetic. Stop the local development server when the exercise ends.

## Deep dive: concepts that matter for security

### Rendering and data flow

The Learn section explains that a component renders an interface from data. Props carry data from a parent to a child. State is owned by the component that changes it. Data flow is one direction. These rules determine where a value appears in the page and who can change it.

A learner studying cross-site scripting should trace a value from input to rendering. If the value comes from a server response and appears as text, the default escaping behaviour matters. If a developer inserts raw markup, the protection is bypassed. The documentation explains the difference between these two cases.

### Effects and external data

An effect synchronises a component with an external system. A common example is fetching data. The documentation explains when effects run and how to clean them up. A learner should remember that anything fetched into the browser is visible to the user. Authorization decisions belong on the server.

The caveats in the hooks reference matter here. An effect may run more than once during development. A learner who does not understand this may misread a duplicate request as an attack.

### Forms and input

The form documentation explains controlled inputs and submission. Client-side validation improves the experience but is not a security control. A tester can send a request directly to the server. This point is worth repeating because it appears in almost every web security course.

Pair the form material with the OWASP cheat sheets. Each validation rule has a server-side counterpart. The framework page explains the client behaviour; OWASP explains the risk.

### The legacy redirect

The legacy host redirects to the current site. A learner who follows an old bookmark should update the address in their notes. The redirect is a useful signal that the documentation moved. It is not evidence that the old content is still maintained.

## Questions learners ask

Is React a framework? The documentation describes it as a library for user interfaces. Routing, data storage, and server behaviour come from other tools. Each has its own documentation.

Does React prevent cross-site scripting? It escapes rendered text by default. It cannot validate server input or protect a session. Read the OWASP material for the full risk.

Which documentation address should I use? Use `react.dev`. An older `legacy.reactjs.org` link redirects to the current Learn section. Update old bookmarks.

Where does authentication belong? On the server. React renders the interface around a session. The protocol rules are in the RFC notes reachable through `[[RFC-Index]]`.

## Verification record

The official documentation at `react.dev` was reached on 2026-11-27. The Learn section was also reached. The legacy host redirected to the current Learn section during verification. That redirect is recorded as evidence of the site migration.

No library version number is asserted in this note. The site documents the current stable release. A learner should record the version installed in the project they are studying. This matters when a reference page describes behaviour that changed in a later release.

Verification here means the official address was reached and the redirect was observed. It does not mean every conceptual claim was rechecked against the full reference. A learner who needs exact API behaviour should open the relevant reference page directly.

The documentation describes a client library. It does not document the server, the build tool, or the hosting platform. Those subjects have their own official sources and are outside the scope of this note.

## References

- [React documentation](https://react.dev/) — React project. Accessed 2026-11-27.
- [React Learn section](https://react.dev/learn) — React project. Accessed 2026-11-27.
- [Legacy React documentation host](https://legacy.reactjs.org/docs/getting-started.html) — React project. Redirected to `react.dev/learn` on 2026-11-27.
