---
title: SMTP Enumeration
aliases:
  - Simple Mail Transfer Protocol Enumeration
  - Mail Server Enumeration
tags:
  - scanning
  - enumeration
  - smtp
  - email
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SMTP Enumeration

> [!info]+ Key idea
>
> SMTP enumeration reads the mail server greeting and supported extensions, then uses commands such as VRFY and EXPN to check whether specific user names exist. It reveals mail infrastructure and account validity, and because those commands are often disabled by default, the result is a direct measure of configuration policy.

## Introduction and purpose

Simple Mail Transfer Protocol, abbreviated SMTP, delivers email between servers and accepts mail from clients. It is defined in RFC 5321 and normally listens on port 25, with ports 587 and 465 used for submission with security extensions. A mail server is a high-value target because it handles communication, reveals internal host names, and often has a user directory behind it.

SMTP enumeration asks what the server announces, which extensions it supports, whether it will confirm user names, and whether it will relay mail for arbitrary recipients. User confirmation turns a list of guessed names into a validated list, which is useful for a password attack. Relay behaviour can turn the server into a conduit for spam.

The purpose in testing is to assess configuration and information disclosure. For defenders, SMTP is a service where small configuration changes have large effects, so enumeration is an effective way to verify that hardening succeeded.

## Protocol background and history

SMTP originated in the early 1980s and was standardised as RFC 821, later replaced by RFC 5321. It is a text-based, command-reply protocol. The server speaks first with a 220 greeting. Commands include `EHLO` to identify the client and request extensions, `MAIL FROM` and `RCPT TO` to describe a message, `DATA` to send it, `VRFY` to verify a user, `EXPN` to expand a mailing list, and `QUIT` to end the session.

Extended SMTP, abbreviated ESMTP, adds capabilities advertised by the `EHLO` reply, such as STARTTLS for encryption and AUTH for authentication. Nmap's `smtp-commands` script records the greeting and the supported command list, which is a compact fingerprint of the server's configuration.

VRFY and EXPN are the classic enumeration commands. RFC 5321 requires VRFY support but permits a server to decline it for privacy, and many servers disable both in practice. A reply code of 250 with a full address means the user exists; 550 means it does not or the command is refused. Because replies can be deliberately generic, a tester must distinguish "user confirmed" from "command answered."

## Technical internals: reading the greeting and verifying users

An SMTP session begins with the server sending a line such as `220 mail.lab.local ESMTP Postfix`. The greeting exposes the configured host name and often the software. Sending `EHLO lab-client` returns a multiline list of extensions, each line beginning with a keyword such as `STARTTLS` or `8BITMIME`.

The verification commands work as follows. After `EHLO`, the tester sends `VRFY username`. If the server replies `250 <username@lab.local>`, the account likely exists. If it replies `550` or `252`, the result is inconclusive or the command is disabled. EXPN works similarly but targets mailing lists and may return multiple addresses.

Relay testing is more delicate. A tester sends `MAIL FROM` and `RCPT TO` with addresses outside the domain and observes whether the server accepts. An open relay accepts mail for arbitrary recipients without authentication. Testing relay in a lab must never deliver real messages; use a local lab mail server with synthetic addresses and no external delivery.

Nmap's `smtp-enum-users` script tests a list of user names with VRFY or EXPN and reports which are accepted. It is categorised as intrusive in some configurations because it sends many requests and can be logged as probing. Use it only with explicit authorization and keep the list small in a lab.

```mermaid
flowchart TD
    A["SMTP port open"] --> B["Read 220 greeting"]
    B --> C["Send EHLO and read extensions"]
    C --> D{"VRFY enabled?"}
    D -->|"Yes"| E["Test candidate user names"]
    D -->|"No"| F["Record verification disabled"]
    E --> G["Record confirmed names"]
    F --> H{"Relay test authorized in lab?"}
    G --> H
    H -->|"Yes"| I["Test relay with synthetic addresses"]
    H -->|"No"| J["Compile evidence"]
    I --> J
```

The diagram places the relay test behind an explicit authorization check. This reflects the real risk that an open relay can be abused to send mail beyond the lab if the server is misconfigured to deliver externally.

## Practical: SMTP enumeration in the lab

The following uses a lab mail server at 192.168.56.10 on a private range, Nmap 7.9x, and Netcat. All output is illustrative and not a recording of a specific machine.

Read the greeting and extension list:

```bash
nc -nv -w 3 192.168.56.10 25
```

Once connected, type:

```text
EHLO lab-client
```

The server replies with its extension lines. Type `QUIT` to close. This manual method shows the raw protocol clearly.

Run Nmap's SMTP command script:

```bash
sudo nmap -p 25 --script smtp-commands 192.168.56.10
```

Illustrative output:

```text
PORT   STATE SERVICE
25/tcp open  smtp
| smtp-commands: mail.lab.local Hello [192.168.56.20]
| 8BITMIME
| STARTTLS
| AUTH PLAIN LOGIN
|_ HELP
```

This is illustrative and not a recording of a specific server. STARTTLS and AUTH indicate security features; the absence of STARTTLS on a server accepting submissions would be a finding.

Check a single user with VRFY manually:

```bash
nc -nv -w 3 192.168.56.10 25
```

Then send:

```text
EHLO lab-client
VRFY alice
QUIT
```

A 250 reply with an address suggests the name exists; a 550 reply suggests it does not or the command is disabled. Use synthetic names such as `alice` and `bob` that you created in the lab, never real identities.

Run the user enumeration script with a small lab wordlist:

```bash
sudo nmap -p 25 --script smtp-enum-users --script-args 'smtp-enum-users.methods={VRFY}' 192.168.56.10
```

Review the script categories first:

```bash
nmap --script-help smtp-enum-users
```

Check the submission port and implicit TLS port as well:

```bash
sudo nmap -sV -p 25,465,587 192.168.56.10
```

Port 587 typically uses STARTTLS, while port 465 uses implicit TLS. Version detection on TLS-only ports may report `ssl/smtp` rather than a plain service. See [[Banner-Grabbing]] for TLS handling.

## Security analysis: exposure, detection, and mitigation

SMTP enumeration exposes host names, software, supported commands, and potentially valid user names. The attack surface includes VRFY and EXPN availability, open relaying, missing STARTTLS, and outdated server software. A confirmed user list is a direct input to password spraying, which makes disabling verification commands a meaningful control.

Detection comes from mail server logs, which record commands and source addresses. A sequence of VRFY attempts for many names from one source is a recognisable pattern. A burst of connections that send EHLO and then close is the signature of a command-scraping script. Network sensors can detect the same pattern if plaintext ports are used.

Mitigation is specific. Disable VRFY and EXPN for unauthenticated clients, or configure them to return generic replies. Require authentication for relaying and ensure the server is not an open relay. Enable STARTTLS on submission ports and prefer implicit TLS where appropriate. Remove verbose banners where practical and keep the mail server patched. Monitor logs for verification attempts and relay probes.

> [!warning]+ Authorized use only
>
> Enumerate SMTP only on a local lab mail server, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never test relay or user validity on third-party mail servers, never send real messages, and use synthetic addresses and dummy credentials only.

> [!important]+ Relay tests need containment
>
> Confirm that the lab server cannot deliver messages outside the isolated network before testing relay. An open relay on a machine with internet access can be abused immediately. Snapshot the lab and verify outbound mail is blocked first.

## Advanced: verification, automation, and detection engineering

Verification of a user name requires care because servers may return generic replies deliberately. Compare VRFY with a second method, such as RCPT TO behaviour on a configured lab server, and record the exact replies. Treat a name as confirmed only when multiple responses agree and the name was created by you in the lab.

Automation parses Nmap's XML for SMTP script output into a report of host, greeting, extensions, and verified names. A Python script can read the `script` elements and flag servers that accept VRFY or lack STARTTLS. Keep raw output for evidence. When enumerating user lists, cap the number of attempts and add a delay so the lab server is not overwhelmed.

Detection engineering uses the lab mail log. Run the enumeration commands, confirm they appear in the log with the source address and commands, then write an alert for repeated VRFY attempts from one source. Test the alert against ordinary client activity to measure false positives. Capturing the plaintext session with tcpdump shows how much is visible before STARTTLS is negotiated.

Integration with remediation is a clean loop. Disable VRFY in the lab server configuration, reload, repeat the test, and confirm the reply changes to a generic refusal. Record both results as before-and-after evidence for the report.

## Common mistakes and misconceptions

Believing that a 250 reply always proves a user exists is wrong; some servers accept all names. Believing that SMTP banners are encrypted is wrong for plain port 25 before STARTTLS. Confusing port 25 relay with port 587 submission is common; they have different roles. Testing relay on a system with internet access is a serious mistake. Forgetting to use synthetic names risks touching real identities.

## Summary

SMTP enumeration reads the greeting and extension list, tests VRFY and EXPN for user validity, and assesses relay behaviour under strict authorization. Nmap's SMTP scripts and manual Netcat sessions implement the workflow. Mitigation disables verification commands, requires authenticated relaying, enables STARTTLS, and keeps software patched. All testing must occur on a contained lab mail server with synthetic addresses, and any relay test must be verified as non-delivering first. Continue with [[SNMP-Enumeration]].

## Worked example: reading an SMTP conversation

A manual Netcat session shows why each line matters. Connect to the lab server with `nc -nv -w 3 192.168.56.10 25`. The server sends `220 mail.lab.local ESMTP Postfix`. Send `EHLO lab-client`. The reply begins with `250-mail.lab.local` and continues with lines advertising `8BITMIME`, `STARTTLS`, `AUTH PLAIN LOGIN`, and `HELP`. Send `VRFY alice`. A reply of `250 2.1.5 alice@lab.local` confirms that synthetic account. Send `VRFY nobody-here` and observe `550 5.1.1` or a generic response. Send `QUIT` and read `221 Bye`.

The numeric codes are the reliable part. 250 means the command succeeded, 550 means it failed, 252 means the server cannot verify but will accept mail, and 220 means service ready. A server that returns 252 for every name is not confirming users; it is declining verification in a standards-compliant way. Record the exact code, not just the prose.

Illustrative lines in this paragraph are protocol examples, not a recording of a specific server.

## Open relay testing with containment

A relay test asks whether the server accepts a message addressed to a recipient outside its own domain from an unauthenticated client. The classic sequence is `MAIL FROM:<sender@example.invalid>`, `RCPT TO:<recipient@example.invalid>`, and then either `DATA` or `RSET`. If RCPT TO is accepted with 250, the server is willing to relay. Sending `RSET` cancels the transaction, which avoids delivering a message.

Containment is essential. Before any relay test, confirm that the lab server has no route to external mail delivery. Use an isolated host-only network and synthetic domains that cannot resolve externally. Never complete a DATA transaction with real content, and never send a message through a server that can reach the internet. The goal is to observe the reply code, not to deliver mail.

A server that requires authentication for relaying is the desired state. Nmap's `smtp-commands` script does not perform relay tests; it only lists supported commands. Relay testing is a separate, more sensitive activity that requires explicit scope approval even in a lab exercise.

## Authentication and STARTTLS behaviour

The EHLO reply tells you whether the server offers `STARTTLS`. If it does, a client can upgrade a plaintext connection to TLS. If it does not, credentials sent with AUTH would cross the network in clear text, which is a configuration finding on a submission port. Reading the EHLO reply is enough to identify the gap without sending credentials.

After STARTTLS, a client normally issues EHLO again because the extension list may change. Nmap's SMTP scripts operate before TLS negotiation, so they see the plaintext advertise. A server that advertises AUTH only after TLS is configured correctly; one that advertises AUTH before TLS on a public port is exposing a credential exchange to observation.

For the lab, a capture with tcpdump before and after a STARTTLS session makes the difference visible: commands and replies are readable in the first case and opaque in the second. This is a concrete demonstration of why encryption matters.

## Extended detection and remediation

Mail servers log connection sources, EHLO names, VRFY commands, and relay attempts. A burst of VRFY commands for different names from one source is the classic enumeration signature. A defender can alert on that pattern and on connections that send EHLO and close without attempting delivery. In the lab, enable verbose logging and confirm which events each Nmap script produces.

Remediation is verified by repeating the same probe. Disable VRFY and EXPN for unauthenticated clients, reload the server, and confirm that `VRFY alice` now returns a generic refusal. Require authentication for relaying and confirm the relay test is rejected. Enable STARTTLS and confirm the EHLO reply advertises it. Keep the before-and-after output as evidence.

A mail server often reveals its host name in the greeting. If that name is internal, it discloses naming structure. Configure a neutral greeting where practical, but recognise that this is defence in depth: the underlying server still needs patching and correct access policy.

## Advanced: automation and integration

A Python script can connect to the lab SMTP port with the standard library `smtplib`, but for banner-level enumeration a raw socket with a short timeout gives more control over the exact commands and replies. Keep the request list small and record raw replies. Do not automate relay tests unless the lab is fully contained and the scope explicitly permits them.

Detection engineering uses the lab log as a sensor. Replay a small VRFY sequence from a script, confirm the log entries, and write an alert for repeated verification commands from one source. Test the alert against ordinary mail client activity to measure false positives. Capture the plaintext session to show which fields an observer can read before STARTTLS.

Integration with identity work is natural. Validated user names from SMTP enumeration are a list of candidates, not proof of weak passwords. Pass them to the password-audit domain only with separate authorization and only with synthetic accounts in the lab. See [[Service-Enumeration]] for the boundary between enumeration and credential testing.

## Common mistakes extended

Treating 252 as confirmation is wrong. Believing a 250 reply always proves a user exists is wrong when the server accepts all names. Confusing port 25 relay with port 587 submission leads to wrong conclusions about policy. Testing relay on a server with internet access is dangerous. Sending real messages violates the lab rules. Assuming SMTP is encrypted because a webmail interface uses HTTPS is wrong; the server-to-server protocol is separate.

## References

- [RFC 5321: Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — IETF, 2008. Accessed 2026-11-25.
- [RFC 3207: SMTP Service Extension for Secure SMTP over TLS](https://www.rfc-editor.org/rfc/rfc3207) — IETF, 2002. Accessed 2026-11-25.
- [Nmap Scripting Engine documentation](https://nmap.org/book/nse.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1087: Account Discovery](https://attack.mitre.org/techniques/T1087/) — MITRE, current. Accessed 2026-11-25.
- [Postfix documentation](https://www.postfix.org/documentation.html) — Postfix project, current. Accessed 2026-11-25.
- [CISA guidance on open mail relays](https://www.cisa.gov/) — CISA, current. Accessed 2026-11-25.
