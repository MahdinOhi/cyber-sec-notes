---
title: Installing Burp's CA Certificate
aliases:
  - Certificate-Installation
  - Burp CA Certificate Installation
tags:
  - burp-suite
  - tls
  - configuration
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Installing Burp's CA Certificate

> [!info]+ Key idea
>
> Installing Burp's CA certificate into the lab browser makes the proxy's generated HTTPS certificates trusted, so encrypted traffic can be viewed and edited instead of failing with a security warning.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Why this is necessary

TLS authenticates servers using certificates signed by trusted certificate authorities. When Burp intercepts HTTPS, it cannot present the real server certificate because it does not have the private key. Instead it generates a certificate for each host and signs it with its own locally generated CA. Unless the browser trusts that CA, the connection shows a warning or fails.

PortSwigger documents that Burp generates this CA the first time it launches, stores it locally, and creates a unique certificate for each installation. The private key is kept in a user specific location on the tester's machine.

> [!warning]+ Trust has a cost
>
> A trusted CA can issue certificates for any hostname. PortSwigger warns that an attacker with the private key could intercept TLS connections without obvious detection. Install it only in a dedicated lab browser profile and remove it after the exercise.

> [!note+] Authorized lab only
>
> Use only lab browsers and local applications. Never install a testing CA into a browser used for banking, email, or real accounts.

## Before you begin

You need Burp running with its proxy listener active, usually on 127.0.0.1 port 8080. You also need a browser dedicated to lab work.

The simplest option is Burp's browser. PortSwigger states that it is preconfigured to work with Burp Proxy and that certificate installation steps are only necessary for an external browser. Open it from the Proxy Intercept tab using the Open Browser control.

## Downloading the certificate

For an external browser, use the in browser interface.

1. Configure the browser to use the proxy listener for both HTTP and HTTPS.
2. Visit `http://burpsuite` or `http://127.0.0.1:8080` in that browser.
3. Find the link to download the CA certificate.
4. Save the file with a clear name such as `burp-lab-ca.crt` in a dedicated lab folder.

PortSwigger documents this interface and notes that it can be disabled in Proxy settings.

## Importing into Firefox

Firefox often maintains its own certificate store.

1. Open Firefox Settings.
2. Go to Privacy and Security.
3. Choose View Certificates.
4. Open the Authorities tab.
5. Choose Import and select the saved certificate file.
6. Trust it for websites.
7. Restart Firefox.

## Importing into Chrome on Linux

Chrome on Linux may use the system trust store depending on the distribution.

1. Open Chrome Settings.
2. Go to Privacy and Security, then Security.
3. Choose Manage certificates.
4. Import the certificate into the Authorities store.
5. If Chrome delegates to the operating system, use the distribution's certificate tool instead.
6. Restart Chrome.

PortSwigger maintains separate pages for Chrome on Windows, Linux, and macOS, and for Safari and Firefox. Follow the page matching your exact platform.

## Mobile devices

PortSwigger documents separate configuration and certificate steps for iOS and Android. These require the device to be configured to use Burp and are beyond a beginner lab. Do not install a proxy CA on a personal phone.

## Verification

Verification has two parts.

```bash
# Inspect the downloaded CA certificate
openssl x509 -in burp-lab-ca.crt -noout -subject -issuer -dates -fingerprint -sha256

# Confirm the proxy listener is active
ss -ltnp | grep 8080
```

The `openssl x509` command prints the certificate fields. `-fingerprint -sha256` produces a hash that can be compared with another copy. The `ss` command confirms the listener.

Then perform the browser check.

1. Close all windows of the lab browser profile.
2. Open a new browser session.
3. Visit a local HTTPS application through the proxy.
4. Confirm no security warning appears.
5. Open the certificate details and confirm the issuer is Burp's local CA.
6. In Burp HTTP history, confirm that the request is visible as a normal HTTP message.

PortSwigger's documentation states that after installation the browser should not display security warnings and the page should load normally. If interception was re-enabled, turn it off again.

> [!warning]+ Illustrative output
>
> The subject, issuer, and fingerprint depend on your Burp installation. Do not copy example values into a report. Record the values you observe.

## Troubleshooting

If a warning names Burp, the CA is not trusted in that browser profile or the browser was not restarted. If the warning names the application, the lab server's own certificate may be self signed or may not cover the hostname.

If no HTTPS requests appear in HTTP history, the browser's HTTPS proxy field is probably unset. Many browsers have separate HTTP and HTTPS settings.

If the browser uses the system store but the certificate was imported into Firefox only, import it again in Firefox.

PortSwigger provides a dedicated troubleshooting page for certificate download problems.

## Security analysis

Installing a CA broadens trust. The lab browser profile should be isolated, and the CA should be removed when the course ends. On a shared machine, the private key location matters because any user who can read it can issue trusted certificates.

The technique is also useful defensively. Understanding how a proxy breaks HTTPS explains why certificate pinning and strict transport policies exist and why users should never install unknown root certificates.

## Edition specific capabilities

Certificate generation and installation work the same way in Burp Suite Community Edition and Professional. The official comparison lists HTTP and HTTPS proxying in Community, and the certificate documentation does not mark installation as Pro only. Burp's browser is available in both. Automated scanning and Collaborator are Pro features and are unrelated to certificate trust.

## Advanced topics

Certificate pinning causes an application to reject the proxy's certificate even when the CA is trusted. PortSwigger documents mobile testing and pinning in a separate section. Choose lab applications that do not pin certificates.

HTTP Strict Transport Security does not stop a proxy with a trusted CA, because the browser sees a valid chain. It does prevent downgrade attacks that rely on plain HTTP.

TLS 1.3 hides more of the handshake from a packet capture but does not hide messages from the proxy after termination.

## Common mistakes

A common error is importing the certificate after opening the browser without restarting it. Another is using a personal browser profile. A third is assuming that a padlock means the proxy is absent; a trusted Burp CA produces a normal padlock.

## Cleanup

Remove Burp's CA from the lab browser trust store, close the profile, delete the downloaded file, stop the listener, and restore the virtual machine snapshot. This step is mandatory on shared machines.

## Background and development

installing Burp's CA certificate is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Installing the CA makes the proxy's generated certificates trusted by the lab browser. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. installing Burp's CA certificate fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Download the CA from the in browser interface and confirm the issuer in a browser certificate view.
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

installing Burp's CA certificate produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Installing the CA makes the proxy's generated certificates trusted by the lab browser. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

A trusted CA can impersonate any site, so it must never be installed in a personal browser profile. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does installing Burp's CA certificate answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. CA certificate installation is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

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

Read [[HTTPS-Tools]], [[TLS-Certificates-Web]], [[Proxy-Configuration-Burp]], and [[Troubleshooting-Burp]]. Transport theory is in `01-Networking-Fundamentals/`.

The vulnerability theory that gives this tool its purpose is documented in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Installing Burp's CA certificate](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate) — PortSwigger, updated 2026-11-23. Accessed 2026-11-25.
- [Installing Burp's CA certificate in Firefox](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate/ca-cert-firefox) — PortSwigger, current. Accessed 2026-11-25.
- [Installing Burp's CA certificate in Chrome on Linux](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate/ca-cert-chrome-linux) — PortSwigger, current. Accessed 2026-11-25.
- [Managing CA certificates in Burp](https://portswigger.net/burp/documentation/desktop/tools/proxy/manage-certificates) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Transport Layer Protection Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
