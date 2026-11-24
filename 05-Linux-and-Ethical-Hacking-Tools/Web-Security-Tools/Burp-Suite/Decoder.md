---
title: Burp Decoder
aliases:
  - Decoder
  - Burp Decoder Tool
tags:
  - burp-suite
  - encoding
  - web-security
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Decoder

> [!info]+ Key idea
>
> Decoder transforms data between encodings such as URL, base64, hexadecimal, and HTML. It is used to understand opaque values found in requests and responses and to prepare payloads for manual tests.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Purpose

Applications often carry values in encoded form. A cookie may contain base64, a parameter may be URL encoded, and a token may be a hexadecimal digest. Decoder lets a tester apply transformations quickly and see the result, without writing a script.

The tool is available in Burp Suite Community Edition. PortSwigger's official comparison lists Decoder among the essential tools in Community.

> [!note+] Authorized lab only
>
> Decode only data captured from your local lab application. Do not paste real credentials or personal data into a shared tool profile.

## Getting data into Decoder

There are two common paths.

Select a string in a message editor and right click, then choose Send to Decoder.

Open Decoder and paste a value directly into the input field.

Once data is present, apply a transformation from the list. Each transformation changes the output panel, and several can be chained in sequence.

## Transformations worth knowing

The most useful transformations are listed below.

URL decoding converts percent encoded bytes into their original form. A value such as `%20` becomes a space.

URL encoding does the reverse and is needed when a payload contains characters with special meaning in a URL.

Base64 decoding converts a base64 string into the bytes it represents. Base64 is an encoding, not encryption, so decoded content is often readable text.

Base64 encoding converts bytes into base64. It is useful for preparing a value that an application expects in that form.

Hexadecimal decoding converts a hex string into bytes. It is useful when inspecting binary tokens or hashes.

HTML decoding converts entities such as `&lt;` into the characters they represent. It helps when analysing how a page displays user input.

Hash functions such as SHA-256 are available as transformations. A hash is a one way digest, so it cannot be reversed. Decoder computes it from an input.

> [!warning]+ Encoding is not security
>
> A base64 value looks opaque but is trivially decoded. Never treat an encoded identifier as a secret. A tester should decode opaque values before concluding that they are safe.

## How data moves through Decoder

The diagram shows the transformation chain.

```mermaid
flowchart TD
    A["Select a value in a message editor"] --> B["Send to Decoder"]
    B --> C["Input panel holds the original text"]
    C --> D["Apply a transformation"]
    D --> E["Output panel shows the result"]
    E --> F{"Another step needed"}
    F -->|yes| D
    F -->|no| G["Copy the result into a request"]
```

The input and output panels are independent. Applying another transformation uses the current output as the new input, which makes chains possible.

## Practical examples

A common task is decoding a JSON Web Token. A JWT has three parts separated by dots: a header, a payload, and a signature. The first two parts are base64 URL encoded JSON.

```text
header:  eyJhbGciOiJIUzI1NiJ9
payload: eyJ1c2VyIjoidGVzdCIsInJvbGUiOiJ1c2VyIn0
```

After base64 URL decoding in Decoder, the first part becomes a JSON object naming the algorithm. The second becomes an object containing claims such as the username and role. The signature cannot be decoded into useful text because it is a binary digest.

Another task is preparing a payload that an application expects to be base64 encoded. Type the plain text into Decoder, apply base64 encoding, then copy the output into the request in Repeater.

A third task is examining a cookie value that appears to be hexadecimal. Decode it and look for readable structure, such as a username or a timestamp.

## Command line equivalents

Linux tools can perform the same transformations.

```bash
# Base64 decode a value
echo "dGVzdA==" | base64 -d

# Base64 encode a value
printf "test" | base64

# URL decode a value with Python
python3 -c "import urllib.parse; print(urllib.parse.unquote('%20test%20'))"

# Compute a SHA-256 digest
printf "test" | sha256sum
```

The `base64` command decodes with `-d`. `printf` avoids the trailing newline that `echo` adds, which matters when computing a digest. The Python snippet uses the standard library `urllib.parse` module. `sha256sum` prints a digest and the input label.

> [!warning]+ Newlines change results
>
> A trailing newline changes a hash or an encoded value. Use `printf` rather than `echo` when exact bytes matter, and confirm the result against Decoder.

## Security analysis

Decoder helps reveal design mistakes. A token that contains a readable role name is a sign that the application may trust client supplied identity data. A value that is a simple counter in binary is predictable. A signature that decodes to a short digest may indicate a weak algorithm, though the algorithm field itself must be read from the header.

These observations are hypotheses. Confirm them by changing the value in Repeater and observing the response. Do not report a design suspicion as a confirmed vulnerability without evidence.

Defenders should not rely on encoding for secrecy and should sign tokens properly. The token theory is in `07-Web-Security/ (see 07-Web-Security/README.md)` and in `04-Cryptography/`.

## Edition specific capabilities

Decoder is a Community Edition tool. The "Explain selected text" feature in the message editor is marked Pro only in the official documentation, so a Community user must interpret decoded values manually. The global search function is also Pro. All transformations described here are available in Community.

## Advanced topics

Multiple encodings can be layered. A value may be base64 encoded after URL encoding. Decoder chains let a tester unwrap each layer in order. The correct order is the reverse of the order in which the application applied them.

Character sets matter. Base64 decoding produces bytes, and the text view assumes an encoding such as UTF-8. If the bytes are not valid text, use the hex view.

Hashing is one way. A hash cannot be decoded back to its input, so avoid describing a hash as encoded data.

## Common mistakes

A common error is assuming base64 is encryption. Another is decoding a value but forgetting to verify the result by sending a modified version. A third is using `echo` in a shell command and getting a different digest because of the trailing newline.

## Cleanup

Clear the Decoder input after the exercise, close lab tabs, and restore the virtual machine snapshot. Do not leave real tokens in a tool panel.

## Background and development

Burp Decoder is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Decoder reveals the content of encoded values found in requests and responses. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. Burp Decoder fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Send a cookie value to Decoder, apply base64 decoding, and read the resulting structure.
6. Compare the new result with the baseline using status, length, headers, and body where relevant.
7. Record the request number and a short note in a test log.
8. Restore the lab snapshot when the exercise ends.

This pattern is deliberately conservative. It is slow enough to keep the tester in control and it produces evidence that can be replayed later. Automating the same steps before understanding them is the most common cause of meaningless results.

## Command and verification reference

The command line complements the graphical interface and provides reproducibility.

| Command | Purpose | When to use |
|---|---|---|
| `curl -i URL` | Show headers and body | Reading the full response |
| `curl -X METHOD URL` | Change the request method | Testing method handling |
| `curl -H "Name: value" URL` | Add a request header | Testing header trust |
| `ss -ltnp` | List listening sockets | Confirming the listener |
| `openssl x509 -in FILE -noout -text` | Read a certificate file | Checking certificate fields |

Every command assumes a local lab address and dummy credentials. Record the exact commands used in a report so that another person can repeat them. Do not copy output from a textbook into evidence, because values depend on the machine and the application.

## Evidence and reporting

Burp Decoder produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Decoder reveals the content of encoded values found in requests and responses. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

Base64 is an encoding rather than encryption, so a decoded value is not a secret. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does Burp Decoder answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. the Decoder tool is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

The first habit is to keep a baseline. Capture a clean request before changing anything and preserve it in a separate tab or file. Every later experiment should be compared with that baseline, not with the most recent result. This prevents a slow drift in which each test is compared with a previously modified message and the original question is forgotten.

The second habit is to change one variable at a time. Whether the variable is a header, a parameter, a method, or a configuration setting, a single change makes the outcome attributable. If two things change together, the result cannot be interpreted and the test must be repeated. This feels slow at first but is faster overall because it avoids repeating ambiguous experiments.

The third habit is to record the result immediately. A short line with the timestamp, the request number, the change, and the observation is enough. It takes seconds to write and saves the much longer task of reconstructing a session from memory. It also becomes the raw material for the findings section of the report.

The fourth habit is to validate anything a tool reports. An automated result, a highlighted difference, or a statistical score is a lead rather than a conclusion. Replay the exact request by hand, read the full response, and confirm that the difference is caused by the change that was made. State clearly in the report what was observed and what is only suspected.

The fifth habit is to clean up. Disable rules, restore scope, close the lab browser profile, delete captured credentials, and return the virtual machine to its snapshot. Remove the CA certificate from the browser trust store when the course ends. These steps protect the next exercise and are especially important on a shared machine.

Edition awareness is part of the same discipline. Community Edition supplies the manual toolkit, while Professional adds automation, scanning, out of band testing, project files, search, and extensions. A lab instruction that assumes a Professional feature will fail for a Community user, so state the edition explicitly whenever a workflow is described.

Finally, keep the purpose in view. The objective is understanding how an application behaves when untrusted input changes, not collecting screenshots. A note or a report is successful when a reader can explain the mechanism, reproduce the observation, and describe the fix. If an explanation cannot be given in plain language, the work is not finished yet.

## Where to go next

## Where to go next

## Where to go next

Read [[Sessions-Web]], [[Authentication-Web]], [[Request-Manipulation]], and [[API-Testing-Burp]]. Cryptographic background is in `04-Cryptography/`.

## References

- [Burp Decoder documentation](https://portswigger.net/burp/documentation/desktop/tools/decoder) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy: JWT](https://portswigger.net/web-security/jwt) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Testing Guide: Testing for Weak Cryptography](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [RFC 4648: Base64 Encoding](https://www.rfc-editor.org/rfc/rfc4648) — IETF, 2006. Accessed 2026-11-25.
- [Python urllib.parse documentation](https://docs.python.org/3/library/urllib.parse.html) — Python Software Foundation, current. Accessed 2026-11-25.
