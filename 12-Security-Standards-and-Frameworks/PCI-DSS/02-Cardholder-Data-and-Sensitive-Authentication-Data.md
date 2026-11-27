---
title: Cardholder Data and Sensitive Authentication Data
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Beginner
tags:
  - pci-dss
  - data-classification
  - tokenization
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI DSS v4.0.1 document library
  - PCI SSC Glossary
---

# Cardholder Data and Sensitive Authentication Data

PCI DSS protects a specific kind of information. To apply the standard well, a reader must know exactly which data elements are in scope and how each element may be handled. This note defines cardholder data and sensitive authentication data, explains the handling rules in original words, and shows where the data tends to appear in real systems.

> [!info]+ Key idea
>
> Cardholder data may be retained when there is a business need, but it must be rendered unreadable when stored. Sensitive authentication data must not be retained after authorization. Knowing which element is which decides what an engineer may build.

## Why classification comes before controls

Engineers often ask whether a system is in scope for PCI DSS. The useful first question is different. Ask what data the system holds, where the data came from, and whether the data could affect the security of the cardholder data environment. Data classification is the practice of labelling information by sensitivity so that different handling rules can be applied.

Classification matters because the payment standard treats data elements differently. A merchant may store a masked version of a card number for customer service. The same merchant may not store the verification code from the back of the card, even in encrypted form. A database that holds only a one-way hash of a number is treated differently from a database that holds a reversible encrypted number. A wrong classification leads either to unnecessary cost or to a serious compliance gap.

The standard uses the term account data as a broad umbrella. Under that umbrella sit cardholder data and sensitive authentication data. The exact definitions belong to the official document, but the concepts are stable and are explained here without reproducing the standard text.

## The data elements

The following table summarizes the two groups. It is a learning aid, not a substitute for the official definitions.

| Group | Element | What it is | Typical retention rule explained in our words |
|---|---|---|---|
| Cardholder data | Primary account number | The long number that identifies the payment account | May be stored when needed, but must be rendered unreadable |
| Cardholder data | Cardholder name | The name printed on the card | Protected when stored with the number |
| Cardholder data | Expiration date | The month and year the card expires | Protected when stored with the number |
| Cardholder data | Service code | A short code on the stripe used by the network | Protected when stored with the number |
| Sensitive authentication data | Full track data | The contents of the magnetic stripe or chip equivalent | Must not be retained after authorization |
| Sensitive authentication data | Card verification code | The short code printed on the card, known by several brand names | Must not be retained after authorization |
| Sensitive authentication data | Personal identification number and PIN block | The secret used at an automated teller machine or chip terminal, and its encrypted form | Must not be retained after authorization |

### The primary account number

The primary account number is the central element. It is sometimes shortened to PAN. It identifies the issuer, the account, and a check digit. A number of 13 to 19 digits is typical. A checksum algorithm called Luhn detects many typing errors, but a valid checksum does not prove that a number belongs to a real account.

The number is valuable because it can be used to initiate a payment. In many card-not-present contexts, a number plus an expiry date and a verification code is enough to complete a purchase. The number also appears in many systems: the point-of-sale terminal, the payment gateway, the database, the receipt, the call center script, the refund tool, and the dispute portal. Each appearance is a place to apply protection.

The first six digits are often called the issuer identification number and are commonly displayed to help a customer recognize the card. The last four digits are widely used in receipts and confirmations. Showing those digits is normal. Showing the full number is not, except where a specific business process genuinely requires it and the system is protected accordingly.

### The other cardholder data elements

Name, expiration date, and service code are cardholder data in their own right. They become especially sensitive when combined with the primary account number. The standard's protection expectations apply to stored cardholder data as a set, not only to the number.

An expiry date alone is not a credential. A name alone is not a credential. The combination matters. A practical classification rule is to treat any record that contains a primary account number as a cardholder data record, and to apply the same protection to the fields attached to it.

### Sensitive authentication data

Sensitive authentication data is used at the moment of authorization to prove that the person presenting the card is entitled to use it. Full track data contains the account number, expiry, service code, and discretionary data from the magnetic stripe. A verification code is the short printed value used mainly for card-not-present purchases. A personal identification number is used with chip and automated teller machine transactions, and a PIN block is its encrypted representation.

The rule is strict. Once authorization is complete, the merchant must not keep these values. That rule applies even when the value is encrypted, and it applies to every copy, including logs, temporary files, and backups. The reason is straightforward. These values enable fraud, and a merchant rarely needs them after the decision has been made. A dispute process may need the card number, but it does not need the verification code.

## Handling rules explained in original words

The rules can be expressed as four practical statements.

First, do not store sensitive authentication data after authorization. Design the application so that the data passes through memory and is discarded. Do not write it to a log, a queue, a cache, or a database. If a third-party service performs authorization, confirm that the service does not return sensitive values to the merchant.

Second, render stored cardholder data unreadable. Encryption, tokenization, and strong one-way hashing are accepted approaches when implemented correctly. Rendering unreadable means that a person who steals the storage medium cannot read the number without a separate key or a separate system.

Third, limit display. Show the minimum number of digits needed for the business process. Customer service agents usually need the last four digits to confirm a card. They do not need the full number.

Fourth, keep only what is needed. Define a retention period for each data store, and enforce it. A database that keeps order records for seven years does not need the account number for seven years. Store a token or a truncated value instead.

> [!warning]+ No real card data in learning material
>
> Every example in this vault uses invented values. Do not copy a number from a real card into a script, a log, a screenshot, or a note, even for a brief test.

## Where account data hides

Data discovery is the process of finding account data across systems. The obvious target is the payment database. The less obvious targets are numerous.

Application logs often contain request bodies. A debugging statement that prints a form submission can write a full card number to disk. Web server logs may capture query strings. Crash dumps contain a snapshot of process memory, which may include a number being processed. Analytics platforms receive events from the checkout flow. Error tracking tools capture stack traces and local variables. Customer relationship management systems store notes typed by agents. Call recordings contain spoken numbers. Email and chat messages carry spreadsheets. Backups copy every one of these stores and preserve old data after the primary store has been cleaned.

```mermaid
flowchart TD
  A["Card data arrives at checkout"] --> B["Payment application memory"]
  B --> C["Authorization request to gateway"]
  B --> D["Order database"]
  B --> E["Application log"]
  B --> F["Error tracking tool"]
  D --> G["Nightly backup"]
  E --> H["Central log platform"]
  H --> I["Analytics export"]
  C --> J["Gateway response"]
  J --> K["Receipt with masked digits"]
```

The diagram shows why a single control is never enough. Data branches into many stores. Some branches are expected and protected. Others are accidental, created by debugging or by integration code. A discovery program examines each branch. It uses pattern scans, database schema reviews, log reviews, and interviews with application owners.

## Protection techniques

Four techniques appear repeatedly in payment systems. They solve related but different problems.

### Masking and truncation

Masking hides part of the value when it is displayed. A common pattern shows the first six and last four digits and replaces the middle with asterisks. Masking protects against shoulder surfing and casual reading, but the underlying value is still stored in full somewhere else. Truncation permanently removes digits before storage. A truncated value cannot be used to make a payment, so it carries much less risk. The choice depends on the business need. If an agent only needs to identify a card, truncation is enough. If a recurring payment needs the number, a token or encryption is required.

### Encryption

Encryption converts a value into unreadable data using a key. Reversible encryption allows an authorized party to recover the original value. That property is useful for recurring billing and for systems that must present the number to a gateway. It also creates a key management burden. The key must be protected, rotated, backed up, and separated from the data. A database that is encrypted with a key stored on the same server offers little protection against an attacker who controls the server.

### Hashing

A hash function produces a fixed-length value from an input, and the process is one way. A strong hash of a primary account number cannot be reversed to recover the number. This makes hashing attractive for search and duplicate detection. A risk exists when the input space is small. Card numbers have structure, and an attacker who guesses the unknown digits may test guesses offline. A keyed hash, where a secret key is combined with the value before hashing, reduces that risk. The key must be protected like an encryption key.

### Tokenization

Tokenization replaces the account number with a token that has no value outside the system that created it. A payment gateway or a token service provider may issue a token that the merchant stores instead of the number. When the merchant charges the customer, it sends the token and the gateway resolves it to the real number. The merchant's systems then never hold the number. This approach reduces both scope and breach impact, but it introduces a dependency on the token service and requires careful handling of the tokenization boundary.

## Retention, backup, and secure disposal

Retention is the decision to keep data for a defined period. Every account data store should have a stated purpose and a stated lifetime. A recurring billing service keeps a token because it needs to charge the customer next month. A support tool keeps the last four digits because an agent needs to identify the card. An analytical dataset may keep only counts and never keep the number at all. When the purpose ends, the data should be removed.

Backups complicate retention. A nightly backup is a point-in-time copy of everything, including data that has since been deleted from the primary store. If a database held cleartext numbers for two years before encryption was introduced, the backup tapes or object storage from that period may still hold them. A remediation project is not complete until those older copies are addressed. Options include restoring and scrubbing the backup, allowing old backups to expire on a defined schedule, or encrypting backup media with keys that are rotated and protected. The chosen approach should be documented and tied to the retention schedule.

Secure disposal means making data unrecoverable. Deleting a file from a filesystem often removes only the directory entry, leaving the content in place until the storage blocks are reused. Overwriting media, using cryptographic erase for encrypted volumes, and following a documented destruction process for physical media are stronger approaches. A disposal record should identify the media, the date, the method, and the person who approved it. For cloud storage, the organization should understand how the provider handles deletion and whether versioning or snapshots retain older copies.

A retention schedule is also useful evidence. It shows that the organization thought about why it holds data and for how long. Assessors may compare the schedule with what they find in storage. A schedule that says account numbers are retained for ninety days while a database contains five years of records is a finding.

## Special situations

E-commerce environments deserve special attention because the cardholder types data into a browser. The page that collects the data may be served by the merchant or by a payment service provider. If the merchant's own web server receives the number, that server is in scope and must protect the data. If a payment service provider hosts the entire payment page, the merchant may handle only a redirect and a confirmation. Even then, the merchant's site can affect the security of the payment flow. A compromised merchant site can redirect a customer to a fake payment page. The scope consequences are explained in [[05-Scope-and-Applicability]].

Call centers receive account data over the telephone. Agents may type the number into a customer relationship management tool. Sound recordings of the call may be stored for training or quality review. Both systems then hold cardholder data. Good designs give agents a masked view, prevent the number from being written to free-text notes, and restrict access to recordings. A script that reads a number aloud should avoid repeating the verification code after authorization.

Service providers receive data from many customers. They need clear contracts that state which data they may store, how long they may keep it, and what evidence they will provide. A service provider that suffers a breach may affect all of its customers, so customer due diligence and ongoing monitoring are part of the protection story. The service provider relationship is examined in [[07-Compliance-Validation]] and in Requirement 12.

## How discovery tools work

A discovery tool scans storage for patterns that resemble account data. It may inspect database tables, file shares, logs, object storage, and endpoint files. Some tools use regular expressions combined with a checksum such as Luhn. Others use machine learning or vendor-specific signatures. A scan result is a lead, not a conclusion. A sixteen-digit number in a product catalogue may be an identifier rather than a card. An analyst reviews candidates and classifies them.

Coverage matters more than speed. A scan that omits backup storage, developer laptops, or a legacy file share will miss data. A good discovery program keeps an inventory of the locations it scanned and the date of each scan. It also records exceptions with a reason. Repeating the scan after a remediation project shows whether the fix worked.

Discovery has limits. Encrypted data does not reveal its contents to a pattern scan. Compressed archives may need to be unpacked. Data in memory is not visible to a storage scan. A discovery result therefore complements, and does not replace, architecture review and interviews with system owners.

## Practical example: a defensive data sanitizer

Purpose: demonstrate how to reduce a synthetic log line to a safe form before it is written to storage. Prerequisites: Python 3.8 or later. Installation: no third-party packages are required. Dependencies: the standard library. The example uses invented values only and performs no network access.

```python
import re

VERIFICATION_PATTERN = re.compile(r"\b(?:cvv|cvc|cav2|cid)\s*[:=]\s*\d{3,4}\b", re.IGNORECASE)
NUMBER_PATTERN = re.compile(r"\b(?:\d[ -]*?){13,19}\b")

def mask_number(value: str) -> str:
    digits = re.sub(r"\D", "", value)
    if len(digits) < 10:
        return "[redacted]"
    return digits[:6] + "*" * (len(digits) - 10) + digits[-4:]

def sanitize(line: str) -> str:
    cleaned = VERIFICATION_PATTERN.sub("[verification-redacted]", line)
    return NUMBER_PATTERN.sub(lambda match: mask_number(match.group()), cleaned)

if __name__ == "__main__":
    synthetic = "synthetic event cvv=123 card=4111111111111112 status=ok"
    print(sanitize(synthetic))
```

Explanation: the verification pattern removes a card verification code from the line before any number masking occurs. The number pattern finds candidate account numbers and replaces the middle digits. A short digit run is replaced entirely. The lambda calls the masking function for each match so that different numbers in the same line are handled independently.

Execution: save as `sanitize.py` and run `python sanitize.py`. Expected output format: a single line with the verification value replaced by a fixed label and the candidate number masked to six leading and four trailing digits. Error handling: malformed matches are ignored and short runs are fully redacted. Security considerations: the script is a demonstration, not a certified data loss prevention tool, and it must never be pointed at real card data in a learning environment. Limitations: it does not detect track data, spelled-out numbers, numbers split across fields, or values in binary files. Testing method: provide three synthetic lines, one with a verification value, one with a long number, and one with neither, and confirm that the first two are changed and the third is unchanged. Code validation status: NOT_TESTED.

## Evidence, testing, and common findings

Assessors look for evidence that classification and handling rules are actually applied. Useful evidence includes a data inventory, a schema review, sample screenshots of displays, configuration exports that show encryption settings, key management records, deletion procedures, and discovery scan results. Evidence should show both the design and the operation of the control. A policy that says values must be masked is weak on its own. A screenshot of the application with masked values and a configuration export that proves masking is enforced is stronger.

Testing procedures in the standard are expressed as actions such as examining records, observing processes, interviewing personnel, and testing systems. At a conceptual level, an assessor will ask the organization to identify where account data is stored, will inspect a sample of those locations, will look for sensitive authentication data that should not exist, and will verify that displayed values are masked. The assessor may run a discovery tool or review the output of one. Exact testing procedure identifiers are part of the copyrighted standard and are not reproduced here.

Common findings follow predictable patterns. Verification codes appear in application logs because a debugging statement was left in production. Full numbers appear in analytics events because the checkout form sends raw fields. Backups of an old database still contain cleartext numbers after the primary database was encrypted. A customer service tool displays the full number even though a masked view would work. A vendor receives a spreadsheet with unmasked numbers. A tokenization project stores both the token and the original number, which cancels the benefit.

Remediation starts with discovery and then removes the data at the source. Delete the values from logs and rotate any credentials exposed with them. Change the application to emit masked values. Purge or re-encrypt old backups according to the documented retention schedule. Update the display layer to show only the digits the role requires. Add a pre-deployment check that fails a build when a known sensitive pattern appears in sample output. Record each fix with a date and an owner so that the same finding does not recur at the next assessment.

## Related requirements and notes

Data handling rules appear across the standard. The requirement on stored account data is covered in [[11-Requirement-3-Protect-Stored-Account-Data]]. The requirement on transmission is covered in [[12-Requirement-4-Encryption-in-Transit]]. Logging is covered in [[18-Requirement-10-Log-and-Monitor]]. Testing and discovery are covered in [[19-Requirement-11-Test-Security]]. Key management is developed further in [[24-TLS-and-Key-Management]].

## Limitations of this note

Definitions and exact applicability rules belong to the official PCI DSS document and the PCI SSC glossary. This note paraphrases the concepts for learning. The verification code has several brand-specific names, and the standard groups them together. The masking pattern shown here is a common practice, not a rule quoted from the standard.

Payment brands may impose stricter handling rules than the common baseline. An organization should check its acquirer agreement and its own policies before choosing a technique. Tokenization implementations differ between providers, and the security of a token depends on the controls at the tokenization boundary. A token that can be redeemed anywhere is closer to a card number than a token that is locked to one merchant. Readers should treat tokenization as a design decision that needs review, not as a label that automatically removes risk.

## References

- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-57 Part 1 Revision 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [PCI Token Service Provider Standard](https://www.pcisecuritystandards.org/standards/token-service-provider-tsp/) — PCI Security Standards Council. Accessed 2026-11-27.
