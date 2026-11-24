---
title: Burp Suite Architecture
aliases:
  - Burp-Suite-Architecture
  - Burp Internal Architecture
tags:
  - burp-suite
  - web-security
  - tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Suite Architecture

> [!info]+ Key idea
>
> Burp is one application containing several tools that share a common message model. Understanding that model and the path a message takes through the proxy explains why a request can be edited once and then reused everywhere.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## A single application with shared state

Burp Suite Desktop is a single Java application. Its tools are not separate processes; they are panels that share a project state. When the proxy records a request, that message becomes available to the site map, Repeater, Intruder, and the other tools through context menus. This is why a test can move from browsing to editing to fuzzing without exporting files.

The shared state has a practical consequence. Scope, session settings, match and replace rules, and listener configuration affect many tools at once. A stale rule can change requests from several tools, which is why a disciplined tester reviews configuration at the start of a session.

> [!note]+ Scope of this note
>
> This note describes the tool architecture and message flow. Installation and first steps are in [[Burp-Suite-Overview]], and the listener details are in [[Proxy-Configuration-Burp]].

## The components

The main components are listed below with their responsibilities.

The proxy listener accepts connections from the browser and forwards them to the target. It also receives responses.

The intercept controller decides which messages pause for human review. Interception is controlled by the Intercept toggle and by rules.

HTTP history stores every observed HTTP request and response in order. WebSockets history does the same for frames after an upgrade.

The site map is a hierarchical view of discovered hosts and paths. It is populated from proxy traffic in Community Edition.

Scope defines the set of hosts and URLs treated as in scope. It drives highlighting and controls which targets automated tools may touch.

Repeater stores editable copies of messages for manual resending.

Intruder substitutes payloads into a request template and sends many variations.

Decoder, Comparer, and Sequencer operate on selected messages rather than on traffic generation.

The message editor is the shared component used to display and change requests and responses across tools.

Scanner and Collaborator are Professional components that sit above the manual tools, using scope and site map to decide what to test.

## The message path

The diagram below shows the flow through the application.

```mermaid
flowchart TD
    A["Burp browser or configured external browser"] --> B["Proxy listener"]
    B --> C["Intercept controller"]
    C --> D["HTTP history and site map"]
    D --> E["Message editor for review"]
    E --> F["Send to Repeater Intruder Decoder Comparer or Sequencer"]
    C --> G["Forward to target application"]
    G --> H["Response returns through the proxy"]
    H --> D
    H --> I["Browser receives the response"]
```

Notice that history and the site map sit on the path but do not block it. They observe. Interception is the only stage that deliberately stops a message.

## The message editor

The message editor is the component a tester spends most time using. It offers several views.

The raw view shows the exact text of the request or response, including the request line, headers, blank line, and body. This is the most faithful representation of what the server sees.

The pretty view formats structured content such as HTML, JSON, or XML, making it easier to read.

The hex view shows the underlying bytes, which matters when testing binary data or unusual encodings.

Editing in the raw view changes the bytes that will be sent. Burp recalculates dependent fields such as Content-Length in most cases. If a message uses HTTP/2, Burp presents it in a readable form even though the wire format is binary.

The Inspector panel, documented by PortSwigger, presents request and response details in a structured form and supports modifying requests. Treat its availability as edition dependent unless confirmed in your installation.

## Shared configuration

Several settings affect all tools.

Scope controls which hosts are considered in scope and which requests are captured or highlighted. It is set under project settings or the Target Scope tab.

Session handling controls how Burp maintains authenticated state. Session handling rules and macros are documented under settings. Treat them as Professional capabilities unless verified in your Community installation.

Match and replace rules rewrite requests or responses automatically. They are part of Community Edition and are documented under the Proxy tool.

Network settings control connections, DNS, TLS, and HTTP behaviour. Upstream proxies are configured here.

Suite settings control updates, performance, temporary files, startup and shutdown, and the REST API.

Project settings control scope, Collaborator, tasks, automatic backup, and logging. Some of these features are Professional.

> [!warning]+ Configuration leaks between exercises
>
> A scope or match rule from a previous lab remains active until you remove it. Review the configuration panel before every new exercise, especially on a shared machine.

## How tools share a message

The context menu is the glue of the architecture. Right clicking a request in HTTP history or the site map offers actions such as sending it to Repeater, sending it to Intruder, decoding a selected string, comparing messages, or requesting a scan in Professional.

This design means a tester captures a message once and reuses it. It also means a modified message in Repeater is a copy; it does not change the original in history. Understanding this copy behaviour prevents confusion when results differ.

## Edition boundaries in the architecture

The Community Edition architecture contains the proxy, intercept controller, history, site map, message editor, and the manual tools. PortSwigger's official comparison lists proxy and history, Repeater, Decoder, Sequencer, Comparer, and the demo Intruder in Community.

Professional adds the full Intruder, the web vulnerability scanner, Collaborator, project files, the global search function, and automatic crawling. The official documentation marks running scans and generating reports as Pro only steps. Tools such as Logger, Organizer, DOM Invader, and engagement tools appear in the documentation, but the comparison page does not list them as Community features, so a Community user should not assume they are present.

## Practical observation

A tester can observe the architecture indirectly.

1. Capture a request in the proxy and note its request number in HTTP history.
2. Send it to Repeater and change a parameter.
3. Confirm that the history entry is unchanged, because Repeater works on a copy.
4. Add a match and replace rule and resend from Repeater.
5. Confirm that the rule changes the outgoing message, showing shared configuration.
6. Remove the rule and verify that behaviour returns to baseline.

This short exercise teaches both the copy model and the shared configuration model.

## Security analysis

A proxy architecture that shares state is convenient but creates risks. A rule intended for one application can affect another. A session handling macro can attach a token from an unexpected browser profile. A scope that is too broad can include traffic outside the engagement.

The defence is a short checklist at session start and end. Record the scope, list active match rules, confirm the browser profile, and clear stale state. At the end, reverse each change.

## Advanced topics

Burp's browser is integrated with the proxy. It is preconfigured with the listener and certificate handling, which removes most setup errors. An external browser requires manual proxy settings and CA installation, described in [[Certificate-Installation]].

Extensions extend the message processing pipeline. In current versions, loading BApp extensions is a Pro capability according to the official comparison. The Montoya API is the current interface and the older Extender API is legacy.

The REST API allows external scripts to interact with Burp. It is configured in Suite settings and can be used for automation, though the exact capabilities depend on the edition.

Project files in Professional store the shared state between sessions. Community uses a temporary project, so all captured data is lost on exit. This is why a Community tester must write notes and save evidence explicitly.

## Common mistakes

The most common error is believing that editing in Repeater changes the original history entry. It does not. Another is forgetting that a match rule affects every tool. A third is assuming that the site map is automatically complete in Community; it is built from browsing only.

## Cleanup

Remove custom rules, reset scope, close the lab browser, and close Burp without retaining sensitive data. Restore the virtual machine snapshot.

## The shared message model

Every tool in Burp works with the same conceptual message: a request, a response, and metadata such as the host, port, status, and time. This is why a message can move from history to Repeater to Decoder without conversion. The message editor is the shared component that renders and edits it.

The model has a consequence for evidence. When a tester modifies a message in Repeater, the change affects only that copy. The original in history stays intact. This is deliberate, because the original records what actually passed through the proxy. Understanding the copy model prevents a tester from assuming that an edited request changed the history entry.

Metadata also travels with the message. Scope marking, comments, and highlighting are attached to the entry rather than to the bytes. In Professional, a project file preserves them between sessions. In Community, they disappear on exit.

## Startup and shutdown behaviour

Burp's startup behaviour is configurable in Suite settings. On launch it offers project choices. Community uses a temporary project, while Professional can create or open a saved project file. The temporary project is stored in a location controlled by the application and is discarded on exit.

Shutdown behaviour is also configurable. A tester should close Burp deliberately rather than killing the process, because captured data and settings may not be written cleanly. This matters most in Professional, where a project file is written to disk.

The REST API and automation settings are part of Suite configuration, not project configuration. Changing them affects every project. A tester who uses scripts should record the API configuration separately.

## Data flow during a scan

In Professional, the scanner uses the same components as manual testing. Seed URLs come from the site map or from selected messages. The crawler discovers more paths and adds them to the site map. The auditor takes each request and inserts test values. Collaborator can provide out of band confirmation. Findings appear in the Dashboard and can be reported.

```mermaid
flowchart TD
    A["Site map seed URLs"] --> B["Crawler adds discovered paths"]
    B --> C["Auditor builds test requests"]
    C --> D["Responses are analysed"]
    D --> E{"Out of band needed"}
    E -->|yes| F["Collaborator records interaction"]
    E -->|no| G["Issue is recorded"]
    F --> G
    G --> H["Tester validates in Repeater"]
```

The diagram shows that scanning does not bypass the manual tools. Validation still happens in Repeater, which is one of the reasons professional testers value the architecture.

## Performance characteristics

HTTP history grows for the whole session. A large application can produce thousands of entries, which consumes memory and slows filtering. Close unused Repeater tabs, clear filters, and restart between exercises.

Intruder and Scanner are the most resource intensive tools. Professional provides performance settings and resource pools to manage concurrency. In Community, the slow demo rate is a deliberate limit rather than a performance problem.

Temporary files are written to a configurable location. On a shared machine, consider where those files land, because captured traffic may be present in them.

## A debugging exercise

A useful way to learn the architecture is to observe configuration effects.

Send a request through the proxy and read it in history. Add a match and replace rule that changes a header. Send the same request again and confirm that the history entry shows the modified header. Disable the rule and confirm that the next request returns to baseline.

Then send the original request to Repeater and edit it. Confirm that the history entry is unchanged. This demonstrates both shared configuration and copy semantics in one short exercise.

Finally, change the target scope and observe how history marking changes without altering the messages. This shows that scope is metadata, not traffic transformation.

## Tool interactions in practice

The architecture becomes visible when tools are used together. A message captured in the proxy can be sent to Repeater for editing. A value inside it can be sent to Decoder. Two messages can be compared in Comparer. A token sample can be collected in Sequencer. Each handoff preserves the message bytes and adds the destination tool's view.

This design has a practical rule: always capture a clean original before editing. Because tools work on copies, the original history entry remains available as a baseline. A tester who edits first and captures later loses the reference point.

The context menu is therefore the central navigation mechanism. Right clicking a request in history or the site map offers the available destinations. The exact menu entries depend on the edition, but the concept is stable.

## Configuration layers

Configuration is split into layers that affect different scopes. Suite settings apply to the whole application and include updates, performance, temporary files, startup behaviour, and the REST API. Project settings apply to the current project and include scope, Collaborator, tasks, backup, and logging. Tool settings apply to individual tools such as Proxy or Intruder.

Changing a suite setting when a project setting was intended is a common error. A useful habit is to state which layer you are editing before changing anything. When a configuration change produces a surprising result, check the other layers.

Session settings are a fourth group. They include session handling rules and macros. They are documented under settings and should be treated as Professional unless confirmed in your installation.

## The message editor in detail

The message editor is shared across tools, so learning it once pays off everywhere. Raw view shows exact bytes and is the correct place to edit a request line or a header. Pretty view formats structured content for reading. Hex view is for binary data.

A line editor above the request pane provides the method and URL in many contexts, which is convenient for quick changes. Editing in the raw view is more faithful because it shows the exact text that will be sent.

For HTTP/2, Burp presents messages in a readable form even though the wire format uses binary frames. Pseudo headers such as `:method` and `:path` appear in the editor. Confirm exact behaviour in your version before planning an exercise around HTTP/2.

## Evidence handling in the architecture

Because tools share state, evidence can be contaminated. A match and replace rule changes messages in every tool. A session rule can attach a token from a different browser profile. A scope change can alter which entries are highlighted.

The remedy is a short pre flight checklist. Review active rules, confirm scope, identify the browser profile, and note the current time. At the end of the session, reverse each change.

In Community Edition the shared state exists only in memory. In Professional it can be saved in a project file, which is convenient but also means the file contains cookies and tokens. Store and delete it accordingly.

## Where to go next

Read [[Burp-Suite-Overview]], [[Proxy-Burp]], and [[Project-Settings]]. Testing workflow is in [[Web-Security-Testing-Methodology]].

The vulnerability theory that gives this tool its purpose is documented in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp Suite documentation home](https://portswigger.net/burp/documentation) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite tools](https://portswigger.net/burp/documentation/desktop/tools) — PortSwigger, current. Accessed 2026-11-25.
- [Burp settings](https://portswigger.net/burp/documentation/desktop/settings) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — PortSwigger, current. Accessed 2026-11-25.
