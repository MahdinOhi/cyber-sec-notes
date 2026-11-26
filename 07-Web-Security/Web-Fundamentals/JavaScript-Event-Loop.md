---
title: JavaScript Event Loop
aliases:
  - Browser Event Loop
  - Event Loop and Task Queue
tags:
  - web-security
  - web-fundamentals
  - browser
  - javascript
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# JavaScript Event Loop

> [!info]+ Key idea
>
> The event loop lets single-threaded JavaScript handle asynchronous work. It runs one task from a queue, then drains microtasks, then allows rendering. Understanding this order explains why some code runs sooner than expected and how long-running tasks can block the page.

## 1. Introduction and Fundamentals

JavaScript in a browser runs on one thread for a given page. Only one piece of code executes at a time. Yet a page can handle clicks, timers, and network responses without freezing. The mechanism that makes this possible is the event loop.

The event loop repeatedly takes a task from a queue, runs it to completion, then processes microtasks, and then allows the browser to update the display. Tasks include script execution, timer callbacks, and event handlers. Microtasks include promise callbacks. Because a task runs to completion, no other task can interrupt it.

This model matters for security in several ways. Long tasks can block the page and enable denial of service within a tab. The order of microtasks can change when a security check runs relative to a state change. Timing differences between tasks can leak information through side channels.

Key terms include task (a unit of scheduled work), task queue (a list of pending tasks), microtask (a short callback that runs after the current task), call stack (the structure of active function calls), and starvation (when a stream of tasks prevents other work from running).

## 2. The Loop

The following diagram shows one iteration of the loop.

```mermaid
flowchart TD
  A["Call stack empty?"] -->|"Yes"| B["Take oldest task from queue"]
  B --> C["Run task to completion"]
  C --> D["Drain microtask queue"]
  D --> E["Update rendering if needed"]
  E --> A
  F["Promise callbacks"] --> D
  G["Timers and events"] --> B
```

In the diagram, the loop waits until the call stack is empty, takes the oldest task, runs it, drains all microtasks, and then allows rendering. Timers and events add tasks. Promise callbacks add microtasks. A microtask scheduled during the microtask phase also runs in the same drain.

### 2.1 Tasks

A task is scheduled by events such as a click, a timer firing, or a network response. The browser places it in a queue. The event loop picks the oldest task when the stack is empty. Only one task runs at a time.

### 2.2 Microtasks

A promise callback is a microtask. After the current task finishes, the engine drains the microtask queue completely before considering the next task. This means a promise callback runs before a timer that was scheduled earlier in the same task.

### 2.3 Rendering

Between tasks, the browser may update the display. Rendering is not guaranteed after every task; the browser chooses based on timing and need. A task that runs for a long time delays rendering and makes the page feel frozen.

### 2.4 Long Tasks

A task that takes more than about fifty milliseconds is called a long task. Long tasks block input handling and rendering. Breaking work into smaller tasks or moving it to a Web Worker improves responsiveness.

## 3. Technical Internals

### 3.1 Timers Are Minimum Delays

`setTimeout(fn, 0)` does not run immediately. It schedules a task that can run after the current task and microtasks finish. The delay is a minimum, not a guarantee. Other tasks may run first.

### 3.2 Promise Ordering

A promise callback runs in the microtask phase. If a task schedules both a timer and a resolved promise, the promise callback runs first. This ordering is deterministic and often surprises developers.

### 3.3 Async Functions

An `async` function returns a promise. Code after an `await` resumes as a microtask. The code before the first `await` runs synchronously in the current task. This distinction affects when state changes become visible.

### 3.4 Starvation

If microtasks keep scheduling more microtasks, the loop never reaches rendering or the next task. This is a form of starvation. An attacker who can trigger such a loop can freeze the page.

## 4. Security Analysis

### 4.1 Threat Model

The attacker may control code that runs in the page through injected script or a third-party library. They can create long tasks, starve the loop, or exploit ordering to bypass a check that runs later than expected.

### 4.2 Timing Side Channels

Because tasks are ordered and timed, an attacker can measure how long a callback takes. If processing time depends on a secret value, timing can leak it. Cross-origin isolation and reduced timer precision are browser defenses against such leaks.

### 4.3 Detection and Prevention

Detection uses performance monitoring to find long tasks and instrumentation to record callback order. Prevention includes limiting untrusted script through a strict CSP, breaking heavy work into chunks, using Web Workers, and avoiding security decisions based on callback ordering.

## 5. Practical Implementation

### 5.1 Observing Order

```javascript
setTimeout(() => console.log('timeout'), 0);
Promise.resolve().then(() => console.log('promise'));
console.log('sync');
```

Purpose: demonstrate execution order. The synchronous log runs first. The promise callback runs in the microtask phase. The timer runs as a later task. Dependencies: a browser console. Expected output order is `sync`, `promise`, `timeout`. Security implication: a security check that relies on a timer may run after a state change. Verification: run the snippet in a lab page.

### 5.2 Measuring a Long Task

```javascript
const observer = new PerformanceObserver(list => {
  for (const entry of list.getEntries()) {
    console.log('long task', Math.round(entry.duration));
  }
});
observer.observe({ type: 'longtask', buffered: true });
```

Purpose: report tasks that exceed the long task threshold. `PerformanceObserver` receives entries of type `longtask`. Dependencies: a browser with the Long Tasks API. Expected output is entries with durations. Security implication: unexpected long tasks may indicate abusive script. Verification: add a busy loop in a lab and confirm an entry appears.

### 5.3 Avoiding Starvation

```javascript
function processChunk(items, index = 0) {
  const end = Math.min(index + 100, items.length);
  for (let i = index; i < end; i++) handle(items[i]);
  if (end < items.length) setTimeout(() => processChunk(items, end), 0);
}
```

Purpose: split large work into tasks so rendering and input can run between chunks. Each chunk processes one hundred items and schedules the next with a timer. Dependencies: a browser. Expected behavior: the page remains responsive. Security implication: a permissive CSP that allows injected script can still starve the loop; chunking helps legitimate work only. Verification: process a large array and check that clicks still register.

### 5.4 A Vulnerable and Secure Check

The vulnerable pattern validates in a timer after using the value.

```javascript
use(userValue);
setTimeout(() => validate(userValue), 0); // Vulnerable: check runs too late
```

The secure pattern validates before use.

```javascript
if (!validate(userValue)) throw new Error('invalid');
use(userValue);
```

Purpose: show that a deferred check does not protect code that already ran. Dependencies: a browser. Expected behavior: the secure version stops invalid values before use. Security implication: ordering mistakes create real logic flaws. Verification: pass an invalid value and confirm it is not used.

## 6. Advanced Topics

### 6.1 Web Workers and Parallelism

Workers have their own event loop. Moving heavy computation to a worker keeps the main thread responsive. Messages between worker and page are asynchronous tasks.

### 6.2 requestAnimationFrame

`requestAnimationFrame` schedules work just before rendering. It is not a microtask and has different ordering. Using it for visual updates aligns work with the browser's paint cycle.

### 6.3 Isolated Worlds

Some extensions and browser features run script in isolated worlds that share the DOM but not JavaScript objects. This is a form of separation relevant to browser security research.

## 7. Common Mistakes and Misconceptions

Believing `setTimeout` with zero delay runs immediately is wrong.

Assuming microtasks are the same as tasks leads to ordering bugs.

Thinking the event loop provides parallelism is incorrect within one thread.

Using a deferred validation check gives a false sense of security.

## 8. Worked Example: Diagnosing a Freeze

### 8.1 The Symptom

A page freezes when loading a large list. The developer records long tasks.

### 8.2 The Diagnostic

```javascript
const observer = new PerformanceObserver(list => {
  console.table(list.getEntries().map(e => ({ name: e.name, ms: e.duration })));
});
observer.observe({ type: 'longtask', buffered: true });
```

Purpose: print long task durations in a table. `console.table` formats the entries. Dependencies: a browser with the Long Tasks API. Expected output is illustrative durations. Interpretation: one very long task points to a synchronous loop. Verification: compare before and after chunking.

### 8.3 Review Checklist

- Are heavy computations chunked or moved to workers?
- Are security checks synchronous before use?
- Is untrusted script limited by CSP?
- Are long tasks monitored?
- Are timing-dependent decisions avoided?

> [!important+] Tasks run to completion
>
> No other task can interrupt a running task. A long task blocks everything, including security-relevant event handlers.

## 9. Applied Event Loop Analysis

### 9.1 Ordering Experiment

```javascript
console.log('A sync');
setTimeout(() => console.log('B timeout'), 0);
Promise.resolve().then(() => console.log('C microtask'));
queueMicrotask(() => console.log('D microtask'));
console.log('E sync');
```

Purpose: confirm the relative order of synchronous code, microtasks, and tasks. Dependencies: a browser console. Expected output order: A, E, C, D, B. Security implication: a state change in a microtask happens before a timer that was scheduled earlier. Verification: run the snippet and compare.

### 9.2 Nested Microtasks

```javascript
function chain(n) {
  if (n === 0) return;
  Promise.resolve().then(() => chain(n - 1));
}
chain(1000);
```

Purpose: show that microtasks can schedule more microtasks in the same drain. A chain of promise callbacks keeps the microtask queue nonempty. Dependencies: a browser. Expected behavior: all callbacks run before the next task. Security implication: an unbounded chain starves rendering. Verification: measure how long the page stays unresponsive.

### 9.3 Task Sources Table

| Source | Adds |
|---|---|
| Timer callbacks | Task |
| Click events | Task |
| Promise callbacks | Microtask |
| queueMicrotask | Microtask |
| requestAnimationFrame | Rendering step |
| Worker messages | Task |

### 9.4 Measuring Responsiveness

```javascript
let last = performance.now();
setInterval(() => {
  const now = performance.now();
  if (now - last > 200) console.warn('delay', Math.round(now - last));
  last = now;
}, 100);
```

Purpose: detect delays in recurring timer execution. A large gap indicates that a long task blocked the loop. Dependencies: a browser. Expected output is illustrative warnings. Security implication: repeated delays may indicate abusive script. Verification: introduce a busy loop and confirm a warning appears.

### 9.5 Avoiding Order-Dependent Security Logic

Security checks should be synchronous and close to the operation they protect. A check scheduled in a timer or microtask may run after the protected action. If asynchronous work is unavoidable, re-check state when the callback runs.

> [!note+] Rendering is not a task
>
> The browser updates the display between tasks when it chooses. Code should not assume that a paint happened after a particular callback.

## 10. Cross-Cutting Considerations

### 10.1 The Loop as a Resource

The event loop is a single shared resource within a page. All tasks compete for it. A task that runs too long delays input, rendering, timers, and security callbacks. This makes responsiveness a safety property as well as a performance concern. An application that processes untrusted data should bound how much work any single task performs.

### 10.2 Microtasks and Fairness

Because the browser drains the entire microtask queue before the next task, a chain of promise callbacks can delay everything else. Library code that schedules recursive microtasks deserves review. When large work must be done asynchronously, tasks with timers or workers are fairer than microtask chains.

### 10.3 Security Callbacks

Some security logic uses timers, such as expiring a client-side cache entry or hiding a warning after a delay. These callbacks are tasks and can be delayed. They should not be the only enforcement point. Server-side expiry and authoritative checks remain necessary.

### 10.4 Testing Asynchronous Behavior

Write tests that use fake timers to control scheduling. Assert the order of state changes rather than relying on wall-clock delays. This catches regressions where a security check moves after the operation it protects.

### 10.5 Review Checklist

- Are heavy loops chunked or moved to workers?
- Are promise chains bounded?
- Are checks synchronous before use?
- Are long tasks monitored?
- Are timers used only for non-critical timing?

| Pattern | Effect |
|---|---|
| Long synchronous loop | Blocks input and rendering |
| Microtask chain | Starves tasks and rendering |
| Timer-based check | May run after state change |
| Worker computation | Keeps main thread free |

> [!note+] Concurrency is cooperative here
>
> Code yields only when it returns to the loop. Nothing preempts a running task.

### 10.6 Worked Scenario: A Slow Search Page

Consider a search page that filters ten thousand records on every keystroke. The handler runs synchronously for each input event, so typing delays grow as the list grows. The fix has three parts. First, debounce the input so that only the latest value triggers work. Second, move the filter into a worker so the main thread stays free. Third, render results in one batch after the worker replies.

```javascript
let timer;
input.addEventListener('input', () => {
  clearTimeout(timer);
  timer = setTimeout(() => worker.postMessage(input.value), 200);
});
worker.onmessage = event => render(event.data);
```

Purpose: combine debouncing with worker offloading. `clearTimeout` cancels the previous scheduled search. The worker performs the expensive filter. The main thread only renders the result. Dependencies: a worker script. Expected behavior: typing remains responsive. Security implication: the worker must validate the input it receives, since it is data from the main thread. Verification: type quickly and confirm that only one result batch is rendered.

### 10.7 Why This Matters for Security

A slow page is not only an annoyance. Security features that depend on timely callbacks, such as session warnings or interaction-based challenges, may be delayed. An attacker who can force long tasks can widen the window in which a stale decision remains in effect. Keeping the loop responsive is therefore part of a resilient design.

Monitoring closes the loop. Record long tasks in production, alert on sustained increases, and keep a runbook for investigating them. When a change introduces a synchronous loop, the metric will show it before users report a freeze.

Async code deserves the same review as synchronous code, because deferring a check changes when it takes effect. Trace the order of state changes on paper before trusting a callback-based guard. When a test reproduces a bug only under load, suspect the task order rather than the logic inside a single callback. Recording timestamps around each asynchronous boundary usually makes the cause clear within one debugging session.

## 11. Summary

The event loop runs one task at a time, drains microtasks after each task, and then allows rendering. Timers schedule tasks while promises schedule microtasks, which explains their ordering. Long tasks and microtask starvation cause freezes and can be abused. Chunk work, validate before use, and monitor long tasks.

## References

- [HTML Living Standard: Event loops](https://html.spec.whatwg.org/multipage/webappapis.html#event-loops) — WHATWG. Accessed 2026-11-26.
- [MDN: Event loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model) — Mozilla. Accessed 2026-11-26.
- [MDN: Long Tasks API](https://developer.mozilla.org/en-US/docs/Web/API/Long_Tasks_API) — Mozilla. Accessed 2026-11-26.
- [MDN: Web Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API) — Mozilla. Accessed 2026-11-26.
