---
title: Web Authentication Testing
aliases:
  - Authentication Web
  - Testing Login Mechanisms
tags:
  - web-security
  - authentication
  - tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Web Authentication Testing

> [!info]+ Key idea
>
> Authentication answers the question of who a user is. Testing it means checking that credentials cannot be guessed at scale, that login responses do not leak information, and that the mechanisms around login such as reset and multi factor flows cannot be bypassed.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What authentication is

Authentication is the process of proving an identity. In a web application, the usual proof is a username and password, but the same idea covers tokens, certificates, one time codes, and biometric checks delegated to a device. The application compares the supplied proof with stored information and, if it matches, creates a session for that identity.

It is useful to separate authentication from authorization. Authentication establishes who you are. Authorization decides what you may do. A user can be authenticated successfully and still be denied access to another user's data. The two are tested differently, and the authorization side is covered in [[Authorization-Web]].

> [!note]+ Where the theory lives
>
> The design principles for authentication are in `11-Identity-and-Access-Management/` and the vulnerability classes are in `07-Web-Security/ (see 07-Web-Security/README.md)`. This note explains how to observe and test authentication with tools in a local lab.

## The parts of a login mechanism

A login mechanism is more than a single form. It usually includes several components that a tester must map.

The first component is the credential entry point, often a POST request to a path such as `/login`. The request body contains the username and password fields, possibly with a hidden token. The second is the verification logic on the server, which the tester cannot see directly but can infer from responses. The third is the session creation step, visible as a Set-Cookie header on a successful response. The fourth is a set of supporting flows such as registration, password change, password reset, account lockout, and multi factor verification.

Each component may have its own endpoint and its own tokens. A tester maps them by browsing the application with Burp running and reading HTTP history. Useful columns include the method, path, status code, and length. Filtering history to show only requests containing the word login or password can help in a large application, though the exact filter interface differs between editions.

## How a login request moves through Burp

Understanding the path of a request through the proxy makes the testing steps predictable.

```mermaid
flowchart TD
    A["Browser submits the login form"] --> B["Burp intercepts the request"]
    B --> C["Tester edits the username or password"]
    C --> D["Burp forwards the request to the lab server"]
    D --> E["Server checks the credentials"]
    E --> F["Server returns a response through Burp"]
    F --> G["Burp stores the request and response in history"]
    G --> H["Browser receives the result"]
```

At step B, the request exists only inside Burp and the server has seen nothing. This is where a tester can change a value that the browser interface would not allow, such as an empty password or an extra parameter. At step F, the response is available for inspection before the browser renders it. If the response contains a redirect, the raw Location header can be read even though the browser will follow it immediately.

To test many credentials efficiently, send the login request to Intruder. In Burp Suite Community Edition, Intruder runs as a deliberately limited demo with a slow request rate and restricted options. That is acceptable for a small lab exercise with a short wordlist. Professional Edition provides the full Intruder with multiple threads and advanced payload handling. Never use an aggressive rate against any system, including your own lab, because you may trigger lockouts or disturb other services.

## Mapping authentication behaviour

Before trying values, establish a baseline with known dummy credentials.

Send a request with a correct username and correct password from the lab guide. Record the status code, response length, headers, and body. Then send a request with a correct username and wrong password. Record the same fields. Then send one with a wrong username and the same wrong password. Finally send one with empty fields.

These four cases reveal how the application distinguishes outcomes. If the wrong username and wrong password responses are identical in every way, the application is resisting username enumeration. If they differ in length, wording, or timing, the differences can be used to discover valid usernames. If the empty field response differs, the application may be revealing which validation rule fired.

> [!warning]+ Dummy credentials only
>
> Use only accounts created for the lab, such as test and test. Never use real usernames, passwords from other systems, or leaked credential lists. All examples assume an intentionally vulnerable local application on 127.0.0.1 or an isolated network such as 192.168.56.0/24.

## Testing with curl

Curl gives a repeatable command for each case.

```bash
# Correct credentials in a local lab
curl -i -d "username=test&password=test" http://127.0.0.1:8080/login

# Wrong password with the same username
curl -i -d "username=test&password=wrong" http://127.0.0.1:8080/login

# Wrong username with the same password
curl -i -d "username=nosuchuser&password=test" http://127.0.0.1:8080/login

# Empty fields
curl -i -d "username=&password=" http://127.0.0.1:8080/login

# Show timing to detect a delay on valid usernames
curl -w "status=%{http_code} time=%{time_total}\n" -o /dev/null -s -d "username=test&password=wrong" http://127.0.0.1:8080/login
```

The `-d` flag sends form encoded data. `-i` includes response headers, which is where Set-Cookie and Location appear. `-w` prints a formatted summary; timing differences can indicate that the server performs extra work for a valid username. `-o /dev/null` discards the body so only the summary is printed.

Compare the results byte for byte when the differences are small. Save them to files and use diff, as shown in [[HTTP-Responses]].

## Common authentication tests

The following tests are standard in a lab.

Username enumeration checks whether the application reveals which usernames exist. Compare responses for valid and invalid names with the same wrong password. Look at status, length, body text, headers, and timing.

Password guessing checks whether a weak password is accepted. Use a very short purpose built wordlist in the lab and keep the rate low. Community Intruder's slow rate is actually helpful here for avoiding accidental denial of service.

Response inconsistency checks whether the application behaves differently for a valid username with a wrong password versus an invalid username. Any difference can become an enumeration oracle.

Token checks look at hidden fields such as CSRF tokens. Log in twice and compare the tokens. If a token is reused across sessions or can be omitted, a protection may be ineffective.

Multi factor checks look for a step that can be skipped. In a lab, browse the flow and note each request. Try requesting the post verification page directly in Repeater while using a session that has not completed verification. If it succeeds, the flow can be bypassed.

Password reset checks whether the reset token is predictable, reusable, or tied to the right account. Always use lab accounts and read the reset link from the local mail capture rather than an external service.

## Security analysis

The main risks in authentication are guessing, enumeration, session fixation, credential stuffing, and logic bypass.

Guessing succeeds when weak passwords are allowed or when the rate is not limited. Defences include password policy, rate limiting, and progressive delay. Enumeration succeeds when responses differ. The defence is uniform responses and uniform timing, though perfect timing equality is difficult.

Session fixation succeeds when the application keeps a pre login token after authentication. Rotate the token at login. Credential stuffing uses passwords from other breaches; it is defended against by rate limiting, multi factor authentication, and checking against known compromised passwords.

Logic bypass covers many small mistakes, such as trusting a client side flag that says verification is complete. The defence is to enforce every step on the server.

Detection from the blue team side includes monitoring failed login ratios, repeated requests from one address, and unusual sequences that skip steps. A tester's careful, low volume lab work should produce very little noise; mass fuzzing produces a great deal.

## Edition specific capabilities

Burp Suite Community Edition includes the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a limited demo Intruder. That is enough for all manual authentication tests described here. The full Intruder, the web vulnerability scanner, Burp Collaborator, saved project files, and the global search function are Professional features according to the official edition comparison. Automated crawling to discover all login related endpoints is also a Pro capability, so a Community user should map the application by browsing it manually.

The official getting started guide marks running your first scan and generating a report as Pro only. Plan your lab accordingly: a Community exercise produces evidence in HTTP history and handwritten notes rather than an automatic report.

## Advanced topics

JSON Web Tokens used for authentication carry signed claims. Decode them with Decoder and check the algorithm and claims. Do not assume that the presence of a signature means the application verifies it correctly.

OAuth and OpenID Connect delegate authentication to another service. Testing them involves redirect URIs, state parameters, and token exchange requests. All testing must stay inside a lab setup that you control.

Rate limiting has its own test. Send requests slowly enough to stay within the lab rules and observe when a 429 response appears. Record the threshold. A rate limit that never appears is a finding; one that blocks a single user after three attempts may be an availability problem.

Time based enumeration defences can be defeated by averaging, but that requires a large number of samples. In a beginner lab, simply observing a consistent extra delay is enough to describe the risk.

## Common mistakes

The most common mistake is using different passwords when comparing usernames, which makes every response differ for the wrong reason. Keep all variables fixed except the one being tested. Another is relying on the rendered page instead of the raw response, so a hidden difference is missed. A third is running Intruder with a large wordlist before understanding the request, which wastes time and can lock the lab account.

## Cleanup

Delete any wordlists and result files created during the exercise, clear the lab browser profile, close Repeater tabs containing credentials, and restore the virtual machine snapshot. Never keep real credentials in a lab file.

## Background and evolution of login mechanisms

Early web applications stored passwords in plain text files and compared submitted strings directly. That approach is no longer acceptable, but it explains why so many legacy systems have unusual login behaviour. Modern systems store a salted password hash and compare a computed digest, so the server never keeps the original password. The cryptographic details belong in `04-Cryptography/`.

Authentication mechanisms also evolved from a single username and password field to multi step flows. Multi factor authentication adds a second proof, such as a code from an application or a hardware token. Single sign on delegates the decision to an identity provider. Each addition introduces another request in the flow and another place where a logic mistake can occur. A tester therefore maps the whole sequence rather than only the first form.

The vocabulary is worth fixing early. Identification is the claim of who someone is, usually a username. Authentication is the proof of that claim. Authorization is the decision about what the identified user may do. Session management keeps the result of authentication available across later requests. These four ideas are separate, and confusing them leads to mislabelled findings.

## A worked login test in the lab

Imagine a local application with a login form and two lab accounts. The tester begins by capturing a normal successful login in HTTP history. The request is a POST with two form fields. The response is a 302 with a Location header and a Set-Cookie header. The tester sends both to Repeater and keeps them as the baseline.

The first experiment changes only the password while keeping a valid username. The response changes from 302 to 200 with an error page. The tester records the status, length, and the exact error text. The second experiment keeps the wrong password but changes the username to one that does not exist. If the response is byte identical, the application resists username enumeration. If any header or body field differs, the difference is recorded.

The third experiment removes the hidden token from the request. If the login still succeeds, the token was not enforced. The fourth experiment adds an extra field with a role name. If the resulting session has elevated privileges, the application trusted client supplied identity data.

Each experiment uses the same baseline and changes one feature. At the end, the tester has a small set of labelled request and response pairs that can be turned into findings. Nothing in this sequence requires Automation or scanning, and everything stays inside the lab.

## Detecting authentication problems as a defender

Server logs tell a useful story. A single address producing many failed logins suggests guessing. A pattern of failures that alternates between usernames suggests enumeration. A request that skips a step in a multi factor flow suggests a logic bypass attempt.

The countermeasures follow from the observations. Rate limiting slows guessing. Uniform responses and consistent timing reduce enumeration. Server side enforcement of every step prevents bypass. Fresh session identifiers at login prevent fixation. Multi factor authentication reduces the value of a stolen password.

None of these defences depends on hiding the request from the client. A tester can always read and edit it. This is the central lesson of proxy based authentication testing and the reason that client side controls are not security controls.

## Limits of the manual method

Manual testing is precise but slow. A large application may have registration, login, logout, password change, password reset, and several multi factor paths. Mapping all of them by hand takes time, but it produces understanding that automation cannot replace.

Automated scanning can cover more endpoints, but it is a Professional capability in Burp and should never replace manual validation. A scanner can report a missing security header or a reflected value, but it cannot judge whether a response difference is meaningful in context. Use automation for coverage and manual work for judgement.

## Recording authentication evidence

A good report includes the exact login request and response pairs, with tokens redacted. Store the baseline, the wrong password case, and the wrong username case as separate files with descriptive names. Record the status, length, and any timing difference in a small table. This turns a loose sequence of experiments into a reproducible account of what the application did.

## Where to go next

Read [[Authorization-Web]], [[Sessions-Web]], [[Intruder]], and [[Web-Security-Testing-Methodology]]. Vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [OWASP Testing Guide: Authentication Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/04-Authentication_Testing/) — OWASP, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy: Authentication](https://portswigger.net/web-security/authentication) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Intruder documentation](https://portswigger.net/burp/documentation/desktop/tools/intruder) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
