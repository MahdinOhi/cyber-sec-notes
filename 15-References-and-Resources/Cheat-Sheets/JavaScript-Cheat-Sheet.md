---
title: JavaScript Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, javascript, nodejs, web-security, dom]
url: https://developer.mozilla.org/en-US/docs/Web/JavaScript
related_modules: ["07-Web-Security", "14-Practical-Labs-and-CTFs"]
---

# JavaScript Cheat Sheet

> [!info]+ Key idea
>
> JavaScript runs in browsers and on servers through Node.js. It handles page behaviour and network calls. Avoid unsafe DOM sinks and review dependencies.

## 1. Topic and purpose

JavaScript is the main scripting language of the web. In a browser it can change the document, handle events, and call APIs. With Node.js it can run on a server. The same language covers both environments.

This cheat sheet covers core syntax, asynchronous code, DOM safety, and common commands. Examples use synthetic data and a lab page.

## 2. Prerequisites

- A modern browser with developer tools.
- Node.js installed for server-side examples.
- Basic HTML knowledge. See `07-Web-Security/`.

## 3. Command summary

| Command | Syntax | Purpose |
|---|---|---|
| Check Node version | `node --version` | Show installed version |
| Run a file | `node script.js` | Execute a script |
| Start interactive shell | `node` | Open the REPL |
| Initialise a project | `npm init -y` | Create package.json |
| Install package | `npm install package` | Add a dependency |
| Run a script | `npm run <name>` | Run a defined script |
| List audit results | `npm audit` | Check known vulnerabilities |

Check `node --help` and `npm --help` for your version. Treat unchecked flags as `UNVERIFIED`.

## 4. Syntax basics

```javascript
// Variables: const for fixed bindings, let for changing ones.
const labName = "labuser";
let count = 3;
const enabled = true;

// Arrays and objects.
const items = ["alpha", "beta", "gamma"];
const record = { user: labName, count };

// Functions.
function greet(user) {
  return `Hello, ${user}`;
}

const square = (n) => n * n;

console.log(greet(labName), square(count));
```

```javascript
// Conditionals and loops.
if (count > 2) {
  console.log("more than two");
} else {
  console.log("two or fewer");
}

for (const item of items) {
  console.log(item);
}

items.forEach((item) => console.log(item));
```

## 5. Asynchronous code explained

A browser and Node.js use an event loop. Long tasks should not block it. Promises represent work that finishes later. `async` and `await` make promise code readable.

```javascript
// Fetch synthetic data from a lab API.
async function loadData() {
  const response = await fetch("https://api.lab.local/data");
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }
  return response.json();
}

loadData()
  .then((data) => console.log(data))
  .catch((error) => console.error(error.message));
```

`await` pauses the function until the promise settles. A `try` and `catch` block handles errors. Network calls must handle failure.

## 6. DOM and safety

```javascript
// UNSAFE: treats input as markup.
element.innerHTML = userInput;

// SAFE: treats input as text.
element.textContent = userInput;

// SAFE: create an element and set its text.
const node = document.createElement("div");
node.textContent = userInput;
document.body.appendChild(node);
```

DOM sinks such as `innerHTML`, `outerHTML`, and `eval` interpret strings. Use safe APIs. See the XSS Prevention cheat sheet.

## 7. Practical examples in an authorized lab

### Example A: create a lab script

1. Create `/labs/app.js` with the greeting function.
2. Run it with `node /labs/app.js`.
3. Confirm the output appears in the terminal.

### Example B: read a form value

```javascript
const form = document.querySelector("#lab-form");
form.addEventListener("submit", (event) => {
  event.preventDefault();
  const value = new FormData(form).get("labfield");
  document.querySelector("#output").textContent = value;
});
```

Use this in a lab page. Confirm the value appears as text.

### Example C: call a lab API

1. Host a local API with synthetic data.
2. Use `fetch` from the lab page.
3. Check the network tab for the request and response.
4. Add a wrong URL and confirm the error path.

## 8. Output format and interpretation

`console.log` prints to the browser console or terminal. `console.error` marks an error. A failed fetch prints an HTTP status. The network tab shows headers and bodies.

A stack trace names the file and line. Read the first application line in the trace.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `ReferenceError` | Variable not declared | Check spelling and scope |
| `TypeError: undefined` | Missing property | Check the object shape |
| CORS error in browser | API missing headers | Check the API CORS policy |
| Script does not run | Wrong script path | Check the HTML tag |
| `Cannot use import` | Module mode missing | Set type to module in package.json |

## 10. Troubleshooting

Open developer tools and read the console. Confirm the script loaded. Check the network tab for failed requests. For node scripts, add temporary logs to trace values.

For asynchronous bugs, confirm you awaited the promise. A missing `await` often produces undefined data.

## 11. Security considerations

- Avoid `innerHTML` with untrusted data.
- Do not use `eval` on input.
- Validate data from APIs before display.
- Pin dependency versions and run audits.
- Keep secrets out of browser code.
- Use HTTPS for API calls.
- Review third-party scripts.

## 12. Limitations

JavaScript in a browser runs with user permissions. It cannot read arbitrary files. Node.js has broader access. Browser behaviour differs across engines. Transpilers and frameworks add complexity.

## 13. A repeatable learning workflow

1. Create a lab page and script.
2. Print a synthetic value.
3. Read a form value and display it as text.
4. Call a local API with `fetch`.
5. Test the error path.
6. Replace one `innerHTML` use with `textContent`.
7. Record the result.

## 14. Comparison: browser and Node.js

Both run JavaScript. The browser provides the DOM and fetch. Node.js provides file system access and server modules. A browser script cannot read local files. A Node script can. Security rules differ.

## 15. Key terms

A variable binds a value. A promise represents future work. The event loop schedules tasks. The DOM is the document object model. A sink interprets input as code.

A module is a file with exports. An API call is a request to a service. A dependency is an external package. Use these terms in a web script note.

## 16. Study questions

Question: Why prefer `const`? Answer: It prevents accidental rebinding.

Question: What does `await` do? Answer: It waits for a promise to settle.

Question: Why avoid `innerHTML`? Answer: It can interpret untrusted input as markup.

Question: What is the event loop? Answer: The mechanism that schedules asynchronous work.

Question: Why run `npm audit`? Answer: It checks dependencies for known issues.

## 17. Summary

JavaScript drives web behaviour and server scripts. Learn variables, functions, promises, and safe DOM APIs. Test with a lab page and synthetic data. Avoid code-executing sinks and review dependencies. Keep secrets out of client code.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The JavaScript topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to JavaScript and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise JavaScript. It keeps the exercise safe and repeatable.

1. Confirm the lab is isolated from production networks.
2. Write the scope in plain text and keep it beside you.
3. Check the tool version and record it.
4. Create synthetic input before you run a command.
5. Run the smallest useful example first.
6. Read the output line by line and explain each field.
7. Change one setting and observe the difference.
8. Force one error and read the message.
9. Record the command, the output, and your conclusion.
10. Delete temporary files and restore the lab to its starting state.

The tenth step matters as much as the first. A clean lab gives the same result next time. If you skip cleanup, a later exercise may fail for reasons you cannot see. Keep a short journal with a date, a command, and one sentence of interpretation.

## 20. Where this fits in the wider course

The JavaScript material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

Standards and reference material live in `15-References-and-Resources/Documentation/`. Use those notes when you need the exact wording of a specification. Use this cheat sheet when you need the command syntax at hand. Keeping the two roles separate makes both more useful.

## 21. Quick reference checklist

| Check | What to look for |
|---|---|
| Scope | Only lab targets are listed |
| Version | Tool version is recorded |
| Input | Synthetic data is used |
| Syntax | Flags match the installed version |
| Output | Every field is understood |
| Error | One failure case was tested |
| Cleanup | Files and sessions are removed |

Print this table or copy it into your lab journal. Tick each row before you finish a session. A missed row is usually the cause of a confusing result later.

## 22. Self-test questions

Question: What is the first thing to check before running a tool? Answer: Confirm the target is inside your lab scope.

Question: Why record the tool version? Answer: Flags and defaults change. A command from a guide may not match your installation.

Question: Why use synthetic data? Answer: It avoids exposing real credentials or personal information.

Question: What should you do with an unfamiliar flag? Answer: Read the help output and write down its meaning before using it.

Question: Why test a failure case? Answer: Error messages teach the limits of the tool and help you troubleshoot later.

Question: What makes a cheat sheet useful? Answer: It is short enough to scan and accurate enough to trust. Both come from verification.


## 23. Final practice notes

Keep a short record of each JavaScript exercise. Write the date, the lab target, the exact command, and one sentence explaining the result. This record becomes your own reference. It is more useful than a copied guide because it reflects what you actually observed.

When you return to a topic after several weeks, read your record before you read the cheat sheet. Try to predict the command from memory. Then check the table in this note. The gap between your prediction and the real command shows what needs review. Focus on that gap instead of rereading everything.

Share findings carefully. A lab report may contain addresses, file paths, or generated values. Remove anything that identifies a real system. Keep synthetic examples when you explain an idea to another learner. Accuracy and privacy both matter in security work.

Finally, remember that tools change. A flag that works today may be renamed. The official references at the end of this note are the source of truth. Recheck them when you upgrade software or when a command behaves differently from the example shown here.


## Parameters

Function parameters are listed inside the parentheses. Default values use `=` in the signature. Rest parameters collect extra values into an array. A fetch call takes a URL and an options object. Check the type of each value before you use it, because JavaScript does not enforce types at runtime.

## References

- [MDN JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) — MDN contributors. Accessed 2026-11-27.

Related vault paths: `07-Web-Security/`, `15-References-and-Resources/Cheat-Sheets/XSS-Prevention-Cheat-Sheet.md`, `15-References-and-Resources/Cheat-Sheets/Python-Cheat-Sheet.md`.
