---
title: IndexedDB
aliases:
  - Indexed Database API
tags:
  - web-security
  - browser-security
  - storage
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# IndexedDB

> [!info]+ Key idea
>
> IndexedDB is an asynchronous, transactional, structured database built into the browser. It holds much more data than Web Storage and supports indexes and queries. It is origin-scoped and fully readable by any script on that origin, so it is not a place for secrets.

## 1. Introduction and Fundamentals

Web Storage stores strings in a simple key-value map. Applications that need to store large amounts of structured data, search records, or work offline need something more capable. IndexedDB is that mechanism. It is a low-level database (a structured store of records with indexes and transactions) provided by the browser.

IndexedDB is asynchronous. Operations return requests, and results arrive through events or promises in newer wrappers. This keeps the main thread responsive when large amounts of data are read or written. It supports transactions (a group of operations that either all succeed or all fail), which protects consistency.

Data is stored as objects in object stores. An object store is comparable to a table. Records are keyed by a value derived from the record or supplied separately. Indexes allow efficient lookup by other fields. A database can contain multiple object stores and indexes, and its structure is versioned through upgrade transactions.

The origin is the security boundary. A page at `https://app.example.com` has a separate IndexedDB from any other origin. The browser does not attach IndexedDB contents to network requests. JavaScript must read and send data explicitly.

> [!important]+ IndexedDB has no HttpOnly equivalent
>
> Any script running on the origin can open the database and read every record. A cross-site scripting flaw exposes all of it. Never store session tokens or sensitive credentials here.

Common uses include offline application data, cached API responses, draft content, and client-side search indexes. Progressive web applications use it for data that must survive a reload and work without a network.

## 2. Technical Internals

### 2.1 Core Objects

The API has several layers. The `indexedDB` property on the window opens a database. A database has a version number. Changing the structure requires opening with a higher version and handling the `upgradeneeded` event, where object stores and indexes are created.

A transaction groups operations on one or more stores. Transactions have a mode: `readonly` or `readwrite`. They are short-lived and automatically commit when no more requests are pending. A request represents a single operation, such as `add`, `put`, `get`, or `delete`.

```mermaid
flowchart TD
  OPEN["Application calls indexedDB.open"] --> UPGRADE{"Version changed?"}
  UPGRADE -->|"Yes"| CREATE["Create object stores and indexes"]
  UPGRADE -->|"No"| TX["Start a transaction"]
  CREATE --> TX
  TX --> REQ["Issue add, get, or put requests"]
  REQ --> RESULT["Handle success or error events"]
```

The diagram shows the lifecycle. Opening may trigger an upgrade. A transaction is then created, requests are issued, and results are handled through events.

### 2.2 A Basic Example

```javascript
const request = indexedDB.open('lab-notes', 1);

request.onupgradeneeded = (event) => {
  const db = event.target.result;
  const store = db.createObjectStore('notes', { keyPath: 'id' });
  store.createIndex('by-title', 'title', { unique: false });
};

request.onsuccess = (event) => {
  const db = event.target.result;
  const tx = db.transaction('notes', 'readwrite');
  const store = tx.objectStore('notes');
  store.put({ id: 1, title: 'Lab one', body: 'Illustrative content' });
  tx.oncomplete = () => db.close();
};

request.onerror = () => console.error('Database open failed');
```

Purpose: create a database, define a store and index, and write one record. `keyPath: 'id'` uses the record's `id` field as the key. `put` inserts or replaces a record. The transaction closes the database on completion. Dependencies: a browser with IndexedDB. Expected result: the record is stored. Verification: open developer tools and inspect the database. Common error: adding a store outside an upgrade transaction, which throws an error. No external system is contacted.

### 2.3 Structured Clone and Storage Limits

IndexedDB uses the structured clone algorithm, which can store many JavaScript types beyond strings, including objects, arrays, dates, and binary data. It cannot store functions or DOM nodes.

Quotas are much larger than Web Storage, often a substantial fraction of available disk, but they are not unlimited. Browsers may prompt the user for permission to store more. Applications should handle quota errors and clean up old data.

## 3. Security Analysis

The defining risk is script access. IndexedDB has no protection from JavaScript running on the origin. An injected script can enumerate databases, read records, and exfiltrate them. This makes it unsuitable for tokens and credentials.

A second risk is untrusted data stored and later rendered. If an application stores user content and later injects it into the DOM with `innerHTML`, that becomes stored DOM XSS. Treat data read from IndexedDB as untrusted and encode it for the output context. Trusted Types help, as described in `[[Trusted-Types-CSP]]`.

Offline caches can become stale. An application that trusts cached authorization data without revalidation may grant access after a permission change. Authorization decisions must be made by the server. Cached data is a performance optimization, not a source of truth.

Storage partitioning affects embedded frames. A third-party frame may see a database keyed by top-level site, preventing cross-site tracking but also preventing shared state. This is part of the broader boundary described in `[[Storage-Isolation]]`.

Detection of misuse includes reviewing what the application writes, inspecting the database in developer tools, and scanning for sensitive values. A security review should ask what would happen if every record became public.

## 4. Practical Implementation

### 4.1 Reading Records Safely

```javascript
const tx = db.transaction('notes', 'readonly');
const request = tx.objectStore('notes').get(1);
request.onsuccess = () => {
  const note = request.result;
  if (note) {
    document.getElementById('title').textContent = note.title;
  }
};
```

Purpose: read a record and render it with `textContent`, which does not interpret markup. Dependencies: an open database with the sample record. Expected result: the title appears as text. Verification: store a title containing a harmless tag and confirm it displays literally. Common error: using `innerHTML` with the stored value, which creates a stored XSS path.

### 4.2 Handling Quota Errors

```javascript
request.onerror = (event) => {
  if (event.target.error && event.target.error.name === 'QuotaExceededError') {
    console.warn('Purge old cache entries');
  }
};
```

Purpose: respond to a full quota. Expected result: the application purges old data rather than failing. Verification: fill storage in a lab and observe the event. Common error: assuming writes are synchronous and wrapping them in try/catch, which does not catch asynchronous errors.

### 4.3 Developer Tools Inspection

Open the Application tab, expand IndexedDB, and inspect the database and its object stores. Each record is visible. This demonstrates the absence of access controls. All data here is illustrative lab content.

### 4.4 A Vulnerable and a Secure Pattern

Vulnerable code stores a bearer token in a record and reads it into a request header. Any injected script can read the database. Secure alternative uses an `HttpOnly` cookie for the session and stores only non-sensitive application data in IndexedDB. Token choices are compared in `[[Secure-Token-Storage]]`.

## 5. Advanced Topics

### 5.1 Choosing IndexedDB Over Other Storage

Use IndexedDB for structured, large, or queried data. Use Local Storage for a few harmless strings, described in `[[Local-Storage-and-Session-Storage]]`. Use Cache Storage for HTTP responses consumed by service workers, described in `[[Cache-Storage]]`. Use cookies for session identifiers.

### 5.2 Deployment by Architecture

An offline-first single-page application stores its working set in IndexedDB and synchronizes with the server when online. It must treat server authorization as authoritative. A server-rendered application may use IndexedDB only for UI state, keeping most data on the server. A microfrontend architecture should namespace database names and object stores to avoid collisions among teams sharing one origin.

### 5.3 Detection and Governance

Maintain a list of databases and the type of data they hold. Review it when adding offline features. Scan code for writes of values that look like credentials. Inspect storage in a test account before release.

### 5.4 Worked Example: An Offline Notes Application

An application lets users edit notes offline. Notes are stored in an object store with a title index. On reconnect, the application sends changes to the server and replaces the local copy with the server response. The team ensures that notes are rendered with `textContent`, so a note containing markup cannot execute. No authorization decision is made from local data; the server validates every request. After a security review, the database contains only note content and timestamps.

### 5.5 Private Browsing and Eviction

In private browsing modes, IndexedDB may be ephemeral or unavailable. Browsers may evict storage under pressure. Applications must handle a missing or empty database gracefully and rebuild from the server. Treat local data as a cache, not as the only copy.

### 5.6 Detailed Schema and Versioning Practice

A sound IndexedDB design starts with a clear schema. Each object store holds one logical record type with a stable key path. Indexes are created only for fields that are actually queried. The database version increments whenever the schema changes, and the upgrade transaction migrates existing records. Skipping a version or changing a store in place corrupts data for returning users.

During upgrade, the application should handle records written by an older version. Add fields with defaults rather than requiring them immediately. Remove obsolete indexes only after the new version is stable. A rollback to an older application version may not be able to read the new schema, so deployments should be forward-compatible where possible.

### 5.7 Detailed Security Walkthrough

Consider an application that caches user profiles in IndexedDB to render them quickly. A developer adds a helper that inserts a value into a page with `innerHTML`. One profile contains a display name with markup. Because that name was stored earlier and is now read back, the injection becomes stored DOM XSS. The fix is to render with `textContent` or a maintained sanitizer, and to enforce Trusted Types described in `[[Trusted-Types-CSP]]`.

A second issue arises if the cached profile includes a permission flag used to show admin controls. After an administrator revokes a user's permission, the cached flag remains true and the interface still shows the control. The server rejects the action, so there is no authorization bypass, but the user sees confusing behavior. Authorization decisions must be made from server responses, not cached data.

### 5.8 Testing and Governance

Inspect the database in developer tools in a test account and confirm it contains no credentials. Add a static analysis rule that flags writes of values whose names suggest secrets. Test quota handling by filling storage in a lab. Test the upgrade path by opening the database with an older version of the application and then a newer one. Document every object store and its data classification.

### 5.9 Choosing Among Client Stores

Use IndexedDB for structured or large data that needs querying. Use Local Storage for a few harmless strings, described in `[[Local-Storage-and-Session-Storage]]`. Use Cache Storage for HTTP responses used by a service worker, described in `[[Cache-Storage]]`. Use cookies for session identifiers, described in `[[Cookie-Attributes]]`. Mixing these roles creates either data leaks or fragile behavior.

### 5.10 Operational Checklist

Use a unique database name per application to avoid collisions when several components share an origin. Keep the version number under source control and increment it only with a tested upgrade path. Define indexes for the queries the application actually performs. Handle every request error, including quota and version change errors. Close the database when a worker or page no longer needs it.

Inspect the database in developer tools during testing. Confirm that records contain only the data the feature needs and no credentials. Add a test that opens the database with the previous schema version and then the new one, verifying that records survive.

### 5.11 Detailed Example of an Offline Sync Loop

An application stores drafts in an object store with a `syncStatus` index. While offline, writes go only to IndexedDB. When connectivity returns, the application queries the index for unsynced records and posts them to the server. On success it marks them synced. If the server rejects a record because it is stale, the application keeps the local copy and asks the user to resolve the conflict.

Authorization is never decided from the local record. The server validates every sync request against the current session and permissions. A user whose access was revoked receives rejections even though the local interface still shows the draft. The interface is a convenience, not a source of truth.

### 5.12 Incident Response

If a leak reveals that a token was stored in IndexedDB, revoke the token server-side and remove the code that persisted it. Clear the object store on the next application start rather than expecting every user to clear browser data. Review other stores for the same pattern. Add a regression test that logs in and enumerates database records looking for credential-shaped values.

### 5.13 Summary

IndexedDB gives the browser a real transactional database for structured client data. It is asynchronous, versioned, and large. Its security profile matches the other script-readable stores: any script on the origin can read every record. Use it for offline and cached data, never for secrets, and keep server authorization authoritative.

### 5.14 Detailed Error Handling

IndexedDB operations fail through events, not exceptions in the calling code. Every request should have an `onerror` handler. Transactions have `onabort` and `oncomplete` handlers. A quota error may arrive on the request, while a version change arrives on the open request as a `versionchange` event. Applications that ignore these events silently lose data.

A practical pattern is to wrap open and transaction operations in promises with explicit rejection. This makes error handling readable and lets application code fall back to the network. A missing database should be treated as a cache miss, not an error shown to the user.

### 5.15 Detailed Backup and Recovery Mindset

Since local data can be evicted, the server must remain the source of truth. An offline application treats the local database as a working copy. On reconnect it sends changes and reconciles conflicts. Users should be told that unsynced edits exist locally. A destructive local operation should be reversible through the server. This mindset prevents data loss and prevents the application from trusting stale local state.

### 5.16 Summary of Security Properties

IndexedDB is origin-scoped, script-readable, not transmitted automatically, persistent, and large. These properties make it excellent for offline data and poor for secrets. Treat every record as potentially visible to any script on the origin and potentially lost at any time. Render stored values safely, keep authorization on the server, and review the data classification of every object store.

### 5.17 Final Review Checklist

List every database and object store in the application. Record what each stores and whether disclosure would be harmful. Confirm that no store contains credentials or tokens. Confirm that stored user content is rendered with safe APIs. Confirm that authorization comes from the server. Confirm quota and version errors are handled. Review the list when adding an offline feature.

### 5.18 Final Design Note

IndexedDB rewards careful schema design and punishes casual use. A versioned database with clear object stores serves an application well for years. A store added without a migration plan breaks returning users. Treat the local database as a cache of server data: useful when offline, replaceable when stale, never authoritative for authorization or secrets.

### 5.19 Detailed Scenario: A Schema Migration

An application version 1 stores notes with a `title` field. Version 2 adds a `tags` field. The developer increments the database version and, in the upgrade transaction, opens the object store and adds an empty `tags` array to every existing record. A test opens version 1, writes a record, then opens version 2 and confirms the record survived with the new field. A second test tries to roll back to version 1 and confirms the application handles the older schema gracefully. This is the level of care a persistent store deserves.

### 5.20 Detailed Scenario: A Quota Exhaustion

A user with a large offline dataset fills the browser quota. A write request fails with `QuotaExceededError`. The application catches it, removes the oldest cached records, and retries. It then shows a message explaining that older offline data was removed. Because the server remains authoritative, the data can be fetched again. The user never loses work that was synced. This behavior is only possible because the application treats local storage as a cache.

### 5.21 Review cadence

Inspect the database in a test account once a quarter and list every object store. Compare with the documentation. An undocumented store is a finding because nobody has classified its data. Review the upgrade path when the schema changes and test it with data written by the previous version.

## 6. Common Mistakes and Misconceptions

Storing tokens in IndexedDB exposes them to any script on the origin.

Rendering stored content with innerHTML creates stored XSS.

Treating cached authorization as authoritative creates access control flaws.

Assuming writes are synchronous leads to missed errors.

Ignoring eviction produces an application that breaks after storage cleanup.

## 7. Summary

IndexedDB is an asynchronous transactional database for structured client-side data. It supports object stores, indexes, and large quotas, and it is scoped to an origin. Its defining security property is that any script on the origin can read it, so it must never hold secrets. Render stored data safely and keep server authorization authoritative. The next note covers Cache Storage.

## References

- [IndexedDB API](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Indexed Database API 3.0](https://w3c.github.io/IndexedDB/) — W3C. Accessed 2026-11-26.
- [Basic IndexedDB concepts](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Basic_Terminology) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [HTML5 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Browser storage limits and eviction criteria](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
