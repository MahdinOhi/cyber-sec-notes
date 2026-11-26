---
title: Prototype Pollution
aliases:
  - JavaScript Prototype Pollution
  - Prototype Chain Poisoning
tags:
  - web-security
  - browser-security
  - javascript
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Prototype Pollution

> [!info]+ Key idea
>
> Prototype pollution happens when an attacker adds or changes properties on a JavaScript object's prototype. Every object that inherits from that prototype then gains the attacker's value. A single poisoned property can change application logic or reach a DOM sink.

## 1. Fundamentals

JavaScript objects inherit properties through a chain called the prototype chain. When code reads `object.color` and the object has no own `color` property, the JavaScript engine looks at the object's prototype, then at that prototype's prototype, and so on until it reaches `Object.prototype` or `null`. Prototype pollution is the act of writing attacker-controlled values into one of these prototype objects, usually `Object.prototype`.

After pollution, many unrelated objects appear to have a new property. Code that checks a setting such as `options.isAdmin` may suddenly see `true` on every options object. Code that builds a URL from `config.endpoint` may read an attacker value. The attack does not require modifying each object. It changes the shared template.

The name uses "pollution" because the prototype becomes contaminated with values that do not belong there. This is a client-side issue when it happens in a browser, and a server-side issue when it happens in Node.js. This note focuses on the browser. [[JavaScript-Execution]] explains the execution model that surrounds these objects.

### Why prototypes exist

Prototypes are the mechanism JavaScript uses for inheritance. They let many objects share methods without copying them. Arrays inherit methods from `Array.prototype`, and ordinary objects inherit methods such as `toString` from `Object.prototype`. This design is efficient and flexible. It becomes dangerous when code treats a user-supplied key as a property name on a plain object.

### Key terms

- Prototype. An object that another object inherits from.
- Prototype chain. The linked list of prototypes the engine searches for a property.
- Own property. A property defined directly on an object, as opposed to an inherited one.
- Gadget. Existing code that reads an inherited property in a security-relevant way.
- Sink. A destination where a polluted value causes harm, such as `innerHTML` or `script.src`.

## 2. Technical internals

### The prototype chain in practice

```javascript
const settings = { theme: "dark" };
console.log(settings.theme);      // "dark", an own property
console.log(settings.toString);   // inherited from Object.prototype

Object.prototype.isAdmin = true;
console.log(settings.isAdmin);    // true, inherited after pollution
```

The third line is the pollution step. The fourth line shows that an object created before the pollution also sees the new property. Inheritance is live, so timing does not protect existing objects.

### The classic merge gadget

Many utilities copy properties from one object to another. A shallow recursive merge that does not filter special keys lets an attacker write to `__proto__`.

```javascript
// Vulnerable recursive merge, simplified.
function merge(target, source) {
  for (const key of Object.keys(source)) {
    if (typeof source[key] === "object" && source[key] !== null) {
      merge(target[key], source[key]);
    } else {
      target[key] = source[key];
    }
  }
  return target;
}

const payload = JSON.parse('{"__proto__": {"polluted": "yes"}}');
merge({}, payload);
console.log({}.polluted);  // "yes" on vulnerable implementations
```

`JSON.parse` creates an own property named `__proto__`, so the key survives into the loop. The merge then assigns to `target["__proto__"]`, which triggers the legacy setter on `Object.prototype` and changes the prototype of the target. Depending on implementation details, the assignment either pollutes `Object.prototype` directly or sets the target's prototype to the attacker object. Both outcomes are dangerous when downstream code inherits from it.

> [!important]+ Library behavior differs
>
> Many popular libraries have patched this pattern. Do not assume a specific version is vulnerable. Test the exact version you use in a local lab.

### The constructor.prototype path

A related path uses `constructor.prototype` instead of `__proto__`. When a sink allows dotted keys, an attacker can reach the prototype through `payload.constructor.prototype.admin = true`. Libraries that set nested properties from strings are common sources.

```javascript
// Vulnerable setter that interprets a dotted path.
function setPath(obj, path, value) {
  const parts = path.split(".");
  let cur = obj;
  for (let i = 0; i < parts.length - 1; i++) {
    cur = cur[parts[i]];
  }
  cur[parts[parts.length - 1]] = value;
}

setPath({}, "constructor.prototype.isAdmin", true);
console.log({}.isAdmin);  // true
```

The path walks from an empty object to its constructor, then to that constructor's prototype, and writes the final property there.

### From pollution to XSS

Pollution alone is often a logic bug. It becomes a browser attack when a gadget reads the polluted property and passes it to a sink. For example, a library that builds a script tag from a configuration object may read `config.url`. If pollution sets `url` to an attacker host, the library loads attacker script into the page. Trusted Types and CSP can block that final step. See [[Trusted-Types-CSP]] and [[CSP-Architecture]].

```javascript
// Gadget: existing code that loads a script from a global config.
const script = document.createElement("script");
script.src = window.config.url;   // Polluted value flows into a sink
document.head.appendChild(script);
```

### Object.freeze and null prototypes

`Object.freeze(Object.prototype)` prevents changes to the base prototype. It is a strong page-wide mitigation but can break libraries that extend prototypes. A null-prototype object created with `Object.create(null)` has no prototype, so it cannot inherit polluted properties.

```javascript
// Defensive object creation for dictionaries that hold user keys.
const dict = Object.create(null);
dict["__proto__"] = "safe";
console.log(dict.polluted);  // undefined, no prototype to pollute
```

Using a `Map` is often clearer than a plain object when keys are untrusted. A `Map` stores keys as data and never interprets them as property names.

## 3. Security analysis

### Threat model

The attacker controls part of an object that application code merges, copies, or walks with a path setter. The attacker cannot run script directly. They want to change a value that trusted code later reads, ideally one that reaches a sink.

### Root cause

User-controlled strings are used as property names on ordinary objects whose prototype chain is writable. The language feature is intentional. The bug is trusting a key without checking special names such as `__proto__`, `constructor`, and `prototype`.

### Prerequisites for exploitation

- An input path that reaches a merge, clone, or path-setting function.
- A function that does not filter dangerous keys.
- A downstream gadget that reads an inherited property in a meaningful context.
- A sink or decision point where the polluted value changes behavior.

### Impact

Impact ranges from denial of service, through authorization logic bypass, to client-side script execution when a gadget reaches a DOM sink. In server runtimes, prototype pollution can escalate to remote code execution in some frameworks. In the browser, the worst case is attacker script in the page origin.

### Detection

- Search dependencies for known vulnerable versions with `npm audit` or a similar tool.
- Test merge functions locally with payloads that use `__proto__` and `constructor.prototype`.
- Check objects for unexpected inherited properties after parsing user input.
- Add a startup check that verifies `Object.prototype` has no unexpected own properties.
- Review code that sets properties from dotted paths or user keys.

### Defense layers

1. Validate keys against an allowlist and reject `__proto__`, `constructor`, and `prototype`.
2. Use `Object.create(null)` or `Map` for dictionaries keyed by user input.
3. Use schema validation libraries that strip unknown keys.
4. Freeze `Object.prototype` early in the page when compatibility allows.
5. Keep libraries updated and pin versions with integrity checks.
6. Enable Trusted Types so polluted values cannot reach HTML and script URL sinks.
7. Use a strict CSP so an injected script tag from a gadget cannot load from an attacker origin.

### Limitations

`Object.freeze` can break code that extends built-in prototypes, so test fully. Schema validation only helps if every entry point uses it. A strict CSP may still allow the attacker origin if it is used for legitimate resources. Prototype pollution research constantly finds new gadgets, so library patching is an ongoing task.

## 4. Practical implementation

This local demo uses a deliberately simplified merge to show the idea and a safe replacement.

```javascript
// vulnerable.js - run in a local page on 127.0.0.1 only.
function unsafeMerge(target, source) {
  for (const key of Object.keys(source)) {
    if (source[key] && typeof source[key] === "object") {
      unsafeMerge(target[key] || {}, source[key]);
    } else {
      target[key] = source[key];
    }
  }
  return target;
}

const input = JSON.parse('{"__proto__": {"isAdmin": true}}');
unsafeMerge({}, input);
document.body.textContent = "isAdmin = " + {}.isAdmin;
```

This code prints `isAdmin = true` in vulnerable engines because the prototype gained the property. It uses dummy data and no network request.

```javascript
// secure.js - reject dangerous keys and use null-prototype storage.
const FORBIDDEN_KEYS = new Set(["__proto__", "constructor", "prototype"]);

function safeMerge(target, source) {
  for (const key of Object.keys(source)) {
    if (FORBIDDEN_KEYS.has(key)) {
      continue;
    }
    const value = source[key];
    if (value && typeof value === "object" && !Array.isArray(value)) {
      const child = Object.create(null);
      safeMerge(child, value);
      target[key] = child;
    } else {
      target[key] = value;
    }
  }
  return target;
}

const clean = safeMerge(Object.create(null), input);
console.log("polluted:", {}.isAdmin === true);  // false
```

The allowlist blocks the three special names. `Object.create(null)` removes the prototype from intermediate objects. The final check confirms that the global prototype stayed clean.

```html
<!doctype html><html><body>
<script src="vulnerable.js"></script>
<script src="secure.js"></script>
</body></html>
```

Save the three files in one folder and serve it with `python -m http.server 8030 --bind 127.0.0.1`. Open the page and read both the body text and the console. The first script shows the pollution, the second confirms it is blocked.

> [!note]+ Illustrative output
>
> Exact results depend on the JavaScript engine and on whether a library overrides assignment behavior. Treat the shown strings as expected observations, not captured evidence.

## 5. Advanced topics

### Real-world gadget chains

Published client-side chains often combine a vulnerable merge in a popular library with a gadget that loads a script or sets `innerHTML`. Researchers report these through bug bounty programs. When you read a report, identify both halves of the chain. Patching the library removes the source; CSP or Trusted Types can break the sink even before a patch arrives.

### Server-side pollution

Node.js applications use the same JavaScript language, so the same merge bugs exist on servers. There, a pollution can affect configuration, template rendering, or authorization checks. The defense rules are identical, but the impact can include the host. Keep the two environments separate in your notes; see `05-Linux-and-Ethical-Hacking-Tools/` for tooling context if needed.

### Interaction with DOM clobbering

DOM clobbering changes properties on `window` and `document` through markup. Prototype pollution changes properties on prototypes through object merging. Both poison values that code trusts, but the entry point differs. An attacker who can inject markup may combine clobbering with a pollution gadget. See [[DOM-Clobbering]].

### Formal verification and linting

Static analysis tools can flag recursive merges and dynamic property writes. Some teams add a runtime guard that freezes `Object.prototype` in production and a test that asserts no unexpected own properties after each parsing step. These controls are cheap compared with a full gadget investigation.

## Summary

Prototype pollution turns a user-controlled key into a shared prototype change. Filter special keys, use null-prototype objects or `Map`, validate schemas, freeze the base prototype when possible, and keep libraries patched. Add Trusted Types and a strict CSP to break the final sink even if pollution occurs.

## Worked Case Study: From Merge to Script Load

A client-side application merges query parameters into a settings object. A library performs a recursive merge. The attacker supplies a JSON value with a `__proto__` key that sets `scriptUrl` on the base prototype. Later, a helper reads `settings.scriptUrl` and assigns it to a script element. Because every settings object inherits the polluted value, the helper loads attacker script.

```mermaid
flowchart TD
  Q["Attacker controlled query object"] --> M["Recursive merge without key filter"]
  M --> P["Object prototype gains scriptUrl"]
  P --> I["Every settings object inherits it"]
  I --> G["Helper reads settings.scriptUrl"]
  G --> S["Script src set to attacker URL"]
  S --> X["Attacker code runs in page origin"]
  M -.-> K["Reject __proto__ constructor prototype"]
  I -.-> NP["Use null prototype dictionaries"]
  S -.-> TT["Trusted Types blocks string URL"]
```

Each dotted control breaks the chain at a different stage. Rejecting special keys removes the source. A null-prototype dictionary prevents inheritance. Trusted Types protects the sink even if both earlier controls fail.

### Local reproduction steps

1. Serve the two scripts from the earlier section on `127.0.0.1`.
2. Open the page and read the displayed pollution result.
3. Change the payload key from `__proto__` to `constructor.prototype` and observe the difference.
4. Add the `FORBIDDEN_KEYS` check and confirm the prototype stays clean.
5. Enable a strict CSP with a `script-src` allowlist and confirm a foreign URL is blocked.

Do not use a real attacker host. Use a dummy string and read the console.

## Gadget Hunting in Practice

A gadget is any existing code that reads an inherited property in a meaningful way. Common categories include:

- Script and stylesheet loaders that read a URL from a configuration object.
- Template renderers that read settings such as delimiters or escape functions.
- Routing code that reads a path or base URL.
- Authorization checks that read flags such as `isAdmin` or `canEdit`.
- Sanitizer configurations that read an allowlist from a plain object.

When you audit a library, search for reads of properties that were never declared as own properties on the object. A read with no local declaration is a potential gadget. Combine that with a reachable merge, and you have a chain.

### Measuring impact

Pollution without a gadget is usually a nuisance. Pollution with a gadget that reaches a script URL or an authorization decision is serious. Write down both halves of the chain in your finding. A fix to either half breaks the exploit, but the merge is the root cause and should be patched first.

## Defensive Engineering Details

Use `Object.create(null)` for dictionaries whose keys come from users. A null-prototype object has no inherited properties at all, so `__proto__` becomes an ordinary key. A `Map` is often better because it never converts keys into property names and supports any key type.

Freeze `Object.prototype` early if your dependency set allows it. Place the call before any third-party library initializes. Verify with a test that attempts to add a property and fails silently or throws in strict mode. Some libraries patch prototypes intentionally; freezing breaks them, so test the full application.

Schema validation libraries remove unknown keys by default. Use them at every trust boundary, including query strings, postMessage payloads, and stored configuration. Validation at one entry point is not enough if another path reaches the same merge.

### Common mistakes

- Filtering only `__proto__` and forgetting `constructor` and `prototype`.
- Assuming `JSON.parse` removes special keys. It does not; it creates own properties.
- Using a shallow copy when a nested object still carries the dangerous key.
- Trusting a patched library version without checking the version in the deployed bundle.
- Assuming CSP removes pollution. CSP only helps when the gadget ends in a resource load.

## Summary Table

|Layer|Blocks merge|Blocks gadget|
|---|---|---|
|Key allowlist|Yes|No|
|Null prototype or Map|Yes|No|
|Frozen base prototype|Yes|No|
|Schema validation|Yes|No|
|Trusted Types|No|Yes for browser sinks|
|Strict CSP|No|Yes for script URLs|

Use several layers because new gadgets appear as libraries change.

## Extended Discussion

### JavaScript Property Lookup in Detail

When reading `object.key`, the engine first checks own properties. If none match, it follows the internal prototype link and repeats the search. The chain ends at `Object.prototype` or at `null`. Writing works differently. Assignment creates or updates an own property unless a setter on the prototype intercepts it. The `__proto__` accessor is such a setter, which is why assigning through that key can change an object's prototype.

This distinction explains several confusing observations. A polluted property appears on objects created before the pollution because lookup is live. An own property with the same name hides the polluted value. Deleting the own property reveals it again. Security code that checks a value once and uses it later can be fooled if the value changes in between.

### Dangerous Keys Beyond `__proto__`

Three names deserve special handling: `__proto__`, `constructor`, and `prototype`. A key filter must check all three at every nesting level. A shallow filter applied only to the top level misses nested payloads. A recursive merge must filter at each recursion. Libraries that use a path string must reject these segments anywhere in the path.

### Gadget Categories in More Depth

A gadget that sets a script URL is the most direct path to script execution. A gadget that sets a template delimiter can change rendering in a template engine. A gadget that sets an allowlist can widen what a sanitizer permits. A gadget that sets an authorization flag can bypass a check. Each category needs a different review approach, but all start with an unguarded inherited read.

Search build output for calls that read configuration without a declared own property. In minified bundles this is harder, so keep source maps available for reviews.

### Freezing Trade-offs

`Object.freeze(Object.prototype)` is attractive because it covers every object at once. It can break libraries that add helper methods to built-in prototypes, which was a common pattern in older code. Test the whole application, including third-party scripts, before enabling it in production. A safer incremental approach is to use null-prototype objects for the specific dictionaries that hold user keys.

### Testing Matrix

|Payload|Expected safe result|Control|
|---|---|---|
|`{"__proto__":{"x":1}}`|`{}.x` undefined|Key filter|
|`constructor.prototype.x`|`{}.x` undefined|Path filter|
|Nested `__proto__`|No inherited change|Recursive filter|
|Object.freeze enabled|Assignment fails or is ignored|Runtime guard|
|Map with user keys|No prototype involved|Data structure choice|

Run each case in a local page and record the result. Verify using a fresh object that did not receive the payload directly.

### Self-Check Questions

1. Why does a value appear on old objects after pollution? Lookup follows the shared prototype at read time.
2. What does `Object.create(null)` change? It removes the prototype link.
3. Why must a path setter filter `constructor`? It can walk to `Object.prototype`.
4. Does CSP remove pollution? No. It can only block a gadget that loads a resource.
5. Why is a Map safer for user keys? Keys are data and never become property names.

### Operational Guidance

Add a dependency check to the build that fails on known vulnerable versions of merge libraries. Pin versions and review updates. Add a runtime assertion in staging that verifies `Object.prototype` has no unexpected own properties after a set of representative requests. Keep the assertion out of production if it adds measurable overhead, but run it in a pre-release pipeline.

## References

- [Prototype Pollution Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Prototype_Pollution_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Prototype pollution](https://portswigger.net/web-security/prototype-pollution) — PortSwigger. Accessed 2026-11-26.
- [Object.prototype](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/proto) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Inherited properties and the prototype chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [ECMAScript Language Specification](https://tc39.es/ecma262/) — Ecma International (TC39). Accessed 2026-11-26.
