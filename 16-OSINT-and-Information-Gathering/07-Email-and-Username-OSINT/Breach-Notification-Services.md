---
title: Breach Notification Services
aliases:
  - Breach Notification
  - Compromised Account Alerts
tags:
  - osint
  - email
  - privacy
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Breach Notification Services

> [!info]+ Key idea
>
> Breach notification services tell a person that an address appeared in a known breach dataset. They support self-audit. A notification is a lead about past exposure, not proof that an account is currently compromised.

A breach notification service collects public reports of data breaches and lets a person check whether an address appears in one. Some services also send an email when a new breach mentions an address the person registered. These tools are useful for defensive work. They are also easy to misuse. Checking an address that belongs to someone else is a privacy intrusion.

This note describes self-audit with an address you own or a synthetic address in a lab. It does not include downloading breach corpora, collecting credentials, or querying services for other people.

## Fundamentals

### What these services do

A breach happens when an attacker copies data from a service. The copied data may include email addresses, user names, and sometimes passwords or other profile fields. Security researchers and non-profit projects collect and index some of this data. A notification service lets a person search their own address against that index.

The service returns a list of breach names and dates. It may also say which data types were involved. That result tells the person where to change a password or enable multi-factor authentication. It does not tell the person what an attacker did with the data.

### Types of service

- Address notification services let a person register an address and receive alerts.
- Password checking services let a person test a password without sending it in full.
- Browser and operating system features warn about reused or breached credentials.
- Organisation tools let a domain owner check addresses under that domain.

Each type has different privacy properties. An address notification service learns your address. A password checking service may receive a partial hash. Read the privacy policy before using any of them.

### Why notification matters in OSINT education

A student learns two things from this topic. First, public exposure has consequences. An address published on one service may appear in a later breach. Second, verification has limits. A breach listing is a historical record. It does not prove current account control, and it does not identify a person behind the address.

> [!warning]+ Only check addresses you own
>
> Do not enter another person's address into a notification service. Do not try to learn about someone else's breaches. Do not download or share breach data. Use your own address or a synthetic lab address only.

```mermaid
flowchart TD
  A["Breach reported publicly"] --> B["Service indexes addresses"]
  B --> C["Owner checks own address"]
  C --> D["Notification lists breach and date"]
  D --> E["Owner changes password and enables MFA"]
  E --> F["Record the action and the limit"]
```

The diagram shows the defensive path. The action follows the notification. The last step reminds the reader to record what the notification does not prove.

## Technical Internals

### How an address lookup works

A service stores a normalised form of each address from a breach. Normalisation usually lowercases the domain and may lowercase the local part. The service may hash the address for storage. When a person submits an address, the service normalises it in the same way and looks for a match.

A match means the same string appeared in the indexed dataset. It does not mean the service knows who owns the mailbox today. It does not mean the breach included a password. The service reports which fields were present. Read that field list.

### Notification workflow

A person submits an address and proves control, often by confirming a link sent to that address. The service stores the address in a notification list. When a new breach is added, the service compares the new dataset with the list. It sends an email to the registered address.

The confirmation step is a privacy control. It prevents someone from silently monitoring another person's address. Do not try to bypass it. If you control a lab domain, you may register a synthetic address that you can receive mail for. Otherwise, use a service that does not require registration for a one-time check.

### Password checking and k-anonymity

Some services let a person check a password without sending the whole value. The client computes a cryptographic hash of the password. It sends only the first few characters of the hash. The service returns all stored hashes that share that prefix. The client compares the full hashes locally and reports a match. This design is called k-anonymity because the response hides the query among many candidates.

The hash used in one widely known service is SHA-1. The service uses SHA-1 for this matching purpose, not for password storage in its own systems. A student should not adopt SHA-1 for new password storage. Modern guidance recommends a slow password hashing function such as Argon2id, bcrypt, or scrypt with a salt.

### Verified and unverified breaches

A service may mark a breach as verified when the data could be confirmed against the affected organisation or a credible sample. Unverified listings are treated with more caution. A listing can also be a composite of several incidents. Read the breach description and date. Record the service's status label in the notebook.

Coverage is incomplete. Many breaches are never reported. Some reported datasets are never added to a public service. A missing result does not mean an address is safe. It means the address was not found in that service's index at that time.

## Verification and Analysis

### What a notification proves

A notification supports a narrow claim. The service reports that a normalised address appears in a named breached dataset with a stated date. It does not prove that the address is still in use. It does not prove that a password was exposed unless the service says that field was present. It does not prove that an attacker used the data.

Record the service name, the breach name, the breach date, and the check date. Those four fields make the evidence reusable.

### False positives and false negatives

A false positive can occur when an address is similar but not identical. Normalisation can merge variants. A shared mailbox may produce a match that a different person cared about. A reused address may link two unrelated accounts.

A false negative occurs when the address is absent from the index. This is common. The service may not have the dataset. The address may have been stored with a different spelling. The breach may never have become public. State the limit every time.

### Time and changing status

Breach records change. A service may add a new dataset or revise a breach date. A notification you received last year may now include additional data fields. Record the check date and keep a copy of the result. When writing a report, present the result as of that date.

### Confidence and scope

Use high confidence for the literal result from the service. Use medium confidence for a claim that the address was exposed in that incident, because the dataset may contain errors. Use low confidence for any claim about who used the address. Never publish a breach history for a person who did not authorise it.

## Practical Implementation

### Objective

Carry out a self-audit for an address you own, and demonstrate the k-anonymity idea with a locally generated hash. No breach dataset is downloaded and no third-party address is queried.

### Dependencies

Use Python 3.11 and the standard library. The `hashlib` module provides SHA-1. No network request is required.

### Local k-anonymity demonstration

```python
import hashlib

PASSWORD = "synthetic-lab-passphrase"

full = hashlib.sha1(PASSWORD.encode("utf-8")).hexdigest().upper()
prefix, suffix = full[:5], full[5:]
print(f"prefix sent to a service: {prefix}")
print(f"suffix kept locally: {suffix}")
```

The code hashes a synthetic passphrase and splits the hex digest. Only the five-character prefix would be sent to a service. The suffix stays local. The output is illustrative because the passphrase is fixed in the code. Do not run this with a real password in a shared notebook. Do not treat SHA-1 as guidance for password storage.

### Self-audit workflow

1. Choose an address you own or a synthetic lab address.
2. Select a reputable notification service and read its privacy policy.
3. Submit the address through the official site.
4. Confirm control if the service requires it.
5. Record every returned breach name and date.
6. For each result, change the affected password and enable multi-factor authentication.
7. Record the completion date and the limits of the result.

Do not paste an address into a random website that promises breach data. Use well-known services with published policies. A look-alike site may collect the addresses you submit.

### Recording results

| Field | Example value | Purpose |
|---|---|---|
| Address checked | owned address | Shows scope |
| Service | named official service | Identifies the source |
| Check date | recorded by researcher | Limits the claim |
| Breach name | returned by service | Supporting detail |
| Breach date | returned by service | Historical context |
| Data fields | returned by service | Prevents overclaiming |
| Action taken | password changed | Records the response |
| Not proven | current compromise | Explicit limit |

The table keeps the historical result separate from the action. It also stops a reader from assuming more than the service reported.

### Common errors

A typo in the address produces a false negative. A look-alike domain produces a wrong result. A service may be temporarily unavailable. A notification email may be mistaken for a phishing message. Check the sender and the link before clicking. Open the service directly rather than following a link in an unexpected email.

## Advanced Considerations

### Automation limits

An organisation may want to check many addresses under its own domain. Use the official bulk feature if the service offers one and if you can prove control of the domain. Do not scrape a public lookup endpoint. Do not attempt to enumerate addresses that belong to other domains. A script that queries an address list can be rate limited and can create a privacy incident.

### Researcher privacy and OPSEC

Submitting an address reveals an interest to the service. Use a dedicated research address where possible. Do not use a personal address in a classroom demonstration if you want to avoid adding it to another system. Read retention statements. Delete accounts you create for a lab when the exercise ends.

### Defensive value

The main value is prompt action. A notification tells a person where to rotate a credential. It also highlights reuse. If the same password was used on several services, change all of them. Use a password manager to generate unique values. Enable multi-factor authentication on accounts that support it. These steps reduce the impact of future breaches.

### Legal and ethical limits

Do not use a notification service to investigate another person. Do not publish someone else's breach history. Do not collect passwords from breach data. Do not keep a local copy of a breached credential list. If you receive an unexpected notification for an address you do not control, report it to the service and do not act on it.

### Connecting to the rest of the module

This note relates to [[Public-Email-Exposure]] and [[Email-Verification-Limits]]. [[Privacy-Implications-Email]] explains how to reduce exposure in the first place. [[Synthetic-Identity-Workflows]] gives a safe way to practise. [[Account-Enumeration-Risks]] covers the danger of probing account existence. Cross-domain credential guidance is in `12-Security-Standards-and-Frameworks/` and `11-Identity-and-Access-Management/` in this vault structure.

### The lifecycle of a breach record

Understanding the path from incident to notification helps a student interpret a result. A breach begins when an attacker obtains data from a service. The organisation may discover the incident and publish a notice. A researcher may find a copy of the data on a forum. A notification service may ingest the data, normalise it, and add it to an index. Only then can a user query it.

Each stage introduces delay and uncertainty. The organisation may not know the full scope. The forum copy may be incomplete or a mix of several incidents. The service may deduplicate badly. The normalisation step may change case or strip a plus tag. A result is therefore a processed representation of an event, not the raw event itself. Record the service name and the check date so that a later reader knows which representation was consulted.

A service may later revise a breach. It may change the date or remove the listing after a correction. A notification you saved last year may no longer match the current index. Keep the saved result and label it with its date. Do not overwrite it with a newer query.

### Comparing what services report

| Information | Usually available | Meaning | Limit |
|---|---|---|---|
| Breach name | Yes | Identifies the incident | Names vary between services |
| Breach date | Often | Approximate incident time | May be the discovery date |
| Account presence | Yes | Address appeared in the data | Not proof of account ownership today |
| Data fields | Often | Which field types were exposed | May be incomplete |
| Password exposed | Sometimes | A password hash was in the data | Not the plaintext value |
| Current account state | No | Whether the account is active now | Requires other evidence |
| Who used the address | No | A person's identity | Not available from breach data |

The table shows that services answer a narrow set of questions. A student should resist the temptation to infer a person from a breach listing. The listing describes an address string in a dataset. It does not describe a human being.

### A worked self-audit scenario

A student owns an address used for a lab forum years ago. The student checks the address with a reputable notification service. The service reports one breach with a date and says that email addresses and passwords were included. The student records those fields, then changes the password on any service where it was reused. The student enables multi-factor authentication where available.

The student then considers what the result does not say. It does not say that the forum account is still active. It does not say that an attacker read private messages. It does not say that the same address is used for work. The notebook records those as unknown. A month later, the service adds a second breach. The student checks again, records the new result with a new date, and takes any needed action. The earlier entry stays in the notebook unchanged.

This scenario shows the value of keeping dated records. A breach notification is not a one-time event. It is a recurring input to a personal security routine.

### Common mistakes

The first mistake is checking an address that belongs to someone else. The second is treating a listing as proof of current compromise. The third is assuming that no result means safety. The fourth is reusing a password after a notification. The fifth is clicking a link in an unexpected notification email without verifying the sender.

A sixth mistake is confusing the password check with the address check. The password check uses a partial hash and tells you whether a password was seen. The address check tells you where an address appeared. They answer different questions. Keep the two processes separate in the notebook.

### Privacy considerations for the researcher

A notification service is a third party that learns something about you. Before using one, read what it stores and for how long. Check whether it requires an account. Check whether it sends email that reveals the address to a mail provider. If you want to keep a low profile, use a dedicated alias for the check and delete it afterwards. Do not use a work address for a personal audit if policy forbids it.

The k-anonymity password check deserves a separate note. The client sends a hash prefix, not the full hash. The service cannot learn the password from the prefix alone. However, the prefix still reveals a small amount of information. A student should understand that the design reduces exposure rather than eliminating it. Never send a real password to a service that asks for the plaintext value.

### Organisational use

A domain owner may want to know whether addresses under the domain appear in breaches. Use an official domain search feature and prove control of the domain. Do not try to query addresses one by one for a whole domain through a public endpoint. That creates load and can be treated as abuse. Keep the result at the domain level unless an individual has consented.

The result helps prioritise action. If many addresses appear in one breach, the organisation may need to force a password reset. If a single address appears in several breaches, the user may need targeted help. In both cases, the breach listing is a signal about data exposure, not about a person's behaviour. Avoid blame-oriented reporting. Record the date of each check so that a later reader can tell which results were available at the time of the decision.

## References

- [Have I Been Pwned](https://haveibeenpwned.com/) — HIBP. 2026. Accessed 2026-11-27.
- [Have I Been Pwned API v3 documentation](https://haveibeenpwned.com/API/v3) — HIBP. 2026. Accessed 2026-11-27.
- [Pwned Passwords API documentation](https://haveibeenpwned.com/API/v3#PwnedPasswords) — HIBP. 2026. Accessed 2026-11-27.
- [Firefox Monitor](https://monitor.firefox.com/) — Mozilla. 2026. Accessed 2026-11-27.
- [NIST SP 800-63B — Digital Identity Guidelines, Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST. 2017, with updates. Accessed 2026-11-27.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP Foundation. 2026. Accessed 2026-11-27.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. 2026. Accessed 2026-11-27.
