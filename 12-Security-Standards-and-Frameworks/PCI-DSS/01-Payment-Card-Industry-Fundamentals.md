---
title: Payment Card Industry Fundamentals
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Beginner
tags:
  - pci-dss
  - payments
  - payment-ecosystem
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI Security Standards Council standards overview
  - PCI DSS v4.0.1 document library
---

# Payment Card Industry Fundamentals

This note explains how the payment card industry works and why it created a security standard. It describes the organizations that move a payment from a cardholder to a merchant, the data that travels with each transaction, and the threats that target that data. The note is the starting point for the rest of the PCI DSS category.

> [!info]+ Key idea
>
> A payment card transaction moves account data through many independent organizations. PCI DSS is a shared baseline of security requirements that protects that data wherever it is stored, processed, or transmitted.

## Why payment security needs its own standard

A payment card is more than a piece of plastic. It is a credential that authorizes the movement of money. The number on the card identifies an account that can be debited, and the person who holds the number can often spend from that account. That property makes the number valuable. A stolen card number can be used to buy goods, and a large collection of numbers can be sold to criminals.

The payment system is also unusually complex. A single purchase may touch a terminal, a merchant server, a payment gateway, an acquirer, a card network, and an issuer. Each party is a separate company with its own systems. A weakness in any one of them can expose the card number. No single company can secure the whole chain by itself.

The payment brands solved this problem by agreeing on a common set of security requirements. Those requirements became the Payment Card Industry Data Security Standard, usually shortened to PCI DSS. The standard is maintained by the PCI Security Standards Council, an organization founded by the major payment brands. The Council publishes standards and runs assessor and product qualification programs. The payment brands and acquirers manage compliance programs and decide which entities must validate compliance.

This arrangement explains a common point of confusion. PCI DSS is not a law passed by a government. It is a contractual requirement enforced through payment brand and acquirer agreements. A merchant that accepts card payments normally has a contract with an acquirer, and that contract obliges the merchant to protect card data and to validate compliance. A service provider that handles card data for others has similar obligations.

> [!note]+ Compliance and security are different goals
>
> Compliance means meeting a defined set of requirements at a point in time. Security is the ongoing outcome of managing risk. An organization can pass an assessment and still suffer a breach. The standard is a baseline, not a promise that no attack will succeed.

## A short history of card payment security

The first card payments were processed with paper imprinters. A merchant placed the card in a machine, pressed a roller over the card, and created a paper impression. The merchant sent the paper to the acquirer. Security depended on physical control of the paper and on the skill of the clerk.

Magnetic stripes changed the process. A stripe could hold the card number, expiry date, and other data in a form that a terminal could read automatically. The data on a magnetic stripe is static. It does not change from one purchase to the next. A criminal who copies the stripe can create a cloned card. Skimming devices fitted to automated teller machines and point-of-sale terminals exploited exactly that weakness.

The EMV chip standard, named after the three organizations that first developed it, addressed the static data problem. A chip card contains a small computer. During a card-present purchase, the chip generates a unique cryptogram (a short piece of encrypted data) for that transaction. A copied cryptogram cannot be reused for a different purchase. Many regions moved liability for certain fraudulent card-present transactions to the party that did not support chip technology. This change is often called the liability shift. It accelerated chip adoption.

Card-not-present transactions created a different problem. In an online purchase, the merchant never sees the card. The customer types the number into a web form. The merchant cannot verify a chip or a signature. Fraudsters use stolen numbers from data breaches, phishing sites, and web page skimming code. The industry introduced three-domain security, often written as 3-D Secure or 3DS, to add an authentication step at the cardholder's bank or another party. The current PCI standards family includes separate standards for 3DS core components and software development kits.

Contactless payments use near field communication, a short-range radio technology. A tap sends a cryptogram much like a chip insertion. Mobile wallets add another layer by substituting a token (a stand-in value) for the real card number. Tokenization means replacing a sensitive value with a non-sensitive equivalent that has no extrinsic value to an attacker.

Each innovation reduced one risk and introduced new implementation detail. PCI DSS evolved with these changes. Early versions focused on firewall rules, passwords, and encryption. Later versions added requirements for web applications, segmentation, inventory, and risk analysis. The current version is PCI DSS v4.0.1, which is a limited revision of v4.0. The standard can be obtained from the PCI Security Standards Council document library. This note explains concepts in original words and does not reproduce standard text.

Before the Council existed, each payment brand published its own security program. A merchant that accepted one brand might follow a different set of rules for another brand. This duplication was expensive and confusing. The brands created a common standard in 2004 and established the PCI Security Standards Council in 2006 to maintain it. The Council does not audit merchants itself. It writes standards, maintains assessment and scanning programs, qualifies assessors and laboratories, and lists validated products. Compliance programs remain with the payment brands and acquirers. This separation explains why an entity may be asked for the same evidence by two different organizations and why an acquirer is the usual first point of contact for validation questions.

Version changes follow a review cycle. The Council gathers feedback from participating organizations, special interest groups, and public requests for comment. A new major version introduces structural changes, while a limited revision such as v4.0.1 clarifies existing language without adding a new control model. Major versions include a transition period during which the older version may still be used. The standard marks some requirements with a future effective date so that organizations have time to implement them. Readers should always check the current document library and their payment brand program before asserting which version applies on a given date.

## The organizations in a payment transaction

The payment ecosystem has distinct roles. Understanding the roles makes the data flows easier to follow.

The cardholder is the person or organization that holds the card and authorizes purchases. The issuer is the bank or financial institution that gave the card to the cardholder. The issuer holds the account and decides whether to approve a purchase. It also sends the cardholder a bill.

The merchant is the seller. A merchant may be a shop, a website, a mobile application, or a service business. The merchant accepts the card as payment. The acquirer, also called the acquiring bank, is the financial institution that provides the merchant with a merchant account. The acquirer receives transaction data from the merchant and passes it into the card network.

The card network is the infrastructure that connects issuers and acquirers. Well-known networks include Visa, Mastercard, American Express, Discover, JCB, and UnionPay. Each network publishes its own program rules in addition to the common PCI standards. A payment gateway is a service that moves transaction data between a merchant website and an acquirer. A payment processor performs the technical work of authorization, capture, and settlement on behalf of an acquirer or merchant.

Other parties support the chain. An independent sales organization, sometimes called an ISO, sells merchant services and may onboard merchants for an acquirer. An integrator or reseller installs and configures payment systems. A service provider is any entity that stores, processes, or transmits cardholder data on behalf of another entity. Hosting providers, managed security providers, call centers, and payment gateways can all be service providers. The definition matters because service providers have their own validation obligations and must give their customers evidence of compliance.

```mermaid
flowchart TD
  A["Cardholder presents card"] --> B["Merchant terminal or website"]
  B --> C["Gateway or processor"]
  C --> D["Acquirer"]
  D --> E["Card network"]
  E --> F["Issuer"]
  F --> E
  E --> D
  D --> C
  C --> B
  B --> G["Receipt or confirmation"]
```

The diagram shows the authorization path in a simplified form. A request travels from the cardholder to the issuer and a decision travels back. In reality, several messages may pass between the same parties, and the gateway and processor may be the same company. The important lesson is that account data does not stay inside the merchant. It crosses organizational boundaries, and each hop creates a place where data can be exposed.

## The transaction lifecycle

A payment card transaction has several stages. Learning the stages helps a reader understand where data lives and when it is sensitive.

Authorization is the decision to approve or decline a purchase. The merchant sends the card number, amount, and other details to the acquirer. The acquirer forwards the request through the network to the issuer. The issuer checks the account, applies fraud rules, and returns an approval code. The merchant receives the code and completes the sale. At this point the sensitive authentication data used in the transaction should no longer be retained by the merchant.

Capture is the merchant's request to receive the money for an approved authorization. Many point-of-sale terminals capture automatically at the end of the day. E-commerce systems may authorize at order time and capture when goods ship. Clearing is the exchange of transaction details between the acquirer and issuer through the network. Settlement is the transfer of funds, with the issuer crediting the network and the network paying the acquirer, which then credits the merchant.

A chargeback occurs when a cardholder disputes a transaction and the issuer reverses the payment. Chargebacks create records that may contain account data. Dispute portals, email threads, and spreadsheets used by customer service teams are therefore part of the data landscape. Refunds follow a similar path and also produce records.

Card-present transactions take place in the physical world. The card is read by a point-of-sale terminal or an automated teller machine. Chip and contactless transactions include dynamic data that limits replay. Card-not-present transactions take place online, by telephone, or by mail order. The merchant has no physical card and often no reliable way to verify the buyer. Card-not-present fraud is a persistent problem, and it drives much of the web application security work in PCI DSS.

## The data that moves through the system

Two groups of data elements matter in this module. The first group is cardholder data. It includes the primary account number, the cardholder name, the expiration date, and the service code. The primary account number is the long number printed on the card. It is the key identifier for the account. The second group is sensitive authentication data. It includes full track data from the magnetic stripe or chip equivalent, the card verification code printed on the card, and the personal identification number or its cryptographic equivalent.

The two groups have different handling rules. Sensitive authentication data may be used for authorization, but it must not be retained after authorization, even when it is encrypted. Cardholder data may be retained when there is a legitimate business need, but the primary account number must be rendered unreadable wherever it is stored. These rules are explored in detail in [[02-Cardholder-Data-and-Sensitive-Authentication-Data]].

Data appears in more places than the payment application. It can be written to application logs, web server access logs, database audit tables, error reports, crash dumps, analytics platforms, customer relationship management systems, email attachments, chat messages, and call recordings. Backups copy all of those places. A data discovery exercise therefore looks across the whole environment, not only at the obvious database.

## Threats that target payment data

Payment systems attract several classes of attack.

Point-of-sale malware runs on the terminal or on the server that supports it. Some variants read memory and search for card numbers as the payment application processes them. This technique is often called RAM scraping. It works because the application must hold the number in memory to send it onward. Defenses include keeping terminals patched, restricting software installation, and using point-to-point encryption so that a cleartext number never reaches the merchant server.

Web skimming places malicious JavaScript on a checkout page. The script captures form fields as a customer types them and sends the values to an attacker-controlled server. The compromise may be in the merchant's own code, in a third-party script, or in a content delivery network. Defenses include controlling scripts, monitoring page changes, using a web application firewall, and applying strict content security policy.

Network attackers look for weak firewalls, exposed remote desktop services, shared credentials, and unsegmented networks. Once inside, they move laterally toward the database that holds stored card numbers. Defenses include deny-by-default firewall rules, network segmentation, unique credentials, multi-factor authentication, and logging with alerting.

Insiders and third parties create another class of risk. A contractor with broad access may copy data to a removable drive. A help desk agent may be tricked into resetting a password. A service provider may suffer its own breach. Defenses include least privilege, access reviews, vendor due diligence, and contractual obligations.

Supply chain attacks target the software and hardware that merchants buy. A compromised update or a malicious library can reach many victims at once. Defenses include inventory, patch management, code review, and validated products from recognized programs.

A useful way to connect these threats to the standard is to follow a single fictional breach path. Assume a mid-sized retailer runs a checkout web application in a cloud environment. The application writes the primary account number into an application log for debugging. The log is shipped to a central logging platform that is shared with the corporate information technology team. A developer's account uses a password that was reused on another site. An attacker obtains that password from an unrelated breach and signs in through the virtual private network, because multi-factor authentication was enabled only for administrators. The attacker searches the logging platform, finds the stored numbers, and exports them. No firewall was breached and no malware was installed. Every step used a legitimate credential and a normal feature. The lessons are practical. Remove sensitive values from logs. Give each user a unique identity. Apply strong authentication to all remote access, not only to privileged accounts. Restrict who can query and export the log platform. Review access regularly and alert on unusual exports. This walkthrough shows why the standard spends as much effort on logging, identity, and policy as it does on encryption.

Cloud services change who owns each layer of defense. A merchant that hosts a checkout application in a cloud environment relies on the cloud provider for physical security of the data centers and for the hypervisor. The merchant remains responsible for the guest operating system, the application, identity management, storage permissions, and logging. A common mistake is to assume that the provider is responsible for encryption of data at rest because the provider offers the feature. The feature exists, but the merchant must enable it, choose keys, and control access. The same reasoning applies to managed database services and object storage. Service provider attestations help, but they do not remove the customer's responsibility.

## Worked example: finding possible card numbers in text

A useful beginner exercise is to scan synthetic log lines for strings that might be a primary account number. The example below uses the Luhn algorithm (a simple checksum used by card networks) as a first filter. The data in the sample is invented. No real card number appears anywhere in this note.

Purpose: demonstrate a defensive data discovery check that flags candidate numbers for review. Prerequisites: Python 3.8 or later and no third-party packages. Installation: install Python from the official Python website if it is not already present. Dependencies: the standard library only. The script never connects to a network and never uses real payment data.

```python
import re
import sys

SYNTHETIC_SAMPLE = [
    "order 1001 card 4111111111111112 approved",
    "order 1002 note customer called about delivery",
    "order 1003 card 5500000000000004 approved"
]

def passes_luhn(digits: str) -> bool:
    total = 0
    reverse = digits[::-1]
    for index, char in enumerate(reverse):
        value = int(char)
        if index % 2 == 1:
            value *= 2
            if value > 9:
                value -= 9
        total += value
    return total % 10 == 0

def find_candidates(lines):
    pattern = re.compile(r"\b(?:\d[ -]*?){13,19}\b")
    results = []
    for line_number, line in enumerate(lines, start=1):
        for match in pattern.finditer(line):
            digits = re.sub(r"\D", "", match.group())
            if 13 <= len(digits) <= 19 and passes_luhn(digits):
                results.append((line_number, digits[:6] + "*" * (len(digits) - 10) + digits[-4:]))
    return results

if __name__ == "__main__":
    found = find_candidates(SYNTHETIC_SAMPLE)
    if not found:
        print("No candidate account numbers found in synthetic sample")
        sys.exit(0)
    for line_number, masked in found:
        print(f"candidate on synthetic line {line_number}: {masked}")
```

Explanation: the pattern looks for runs of 13 to 19 digits, with optional spaces or hyphens. The Luhn function doubles every second digit from the right and subtracts nine when the result exceeds nine. A valid checksum suggests, but does not prove, that the string is a card number. The output masks the middle digits so that the script does not create a new copy of the full value. The first six digits are retained because they are commonly displayed as an issuer identifier, and the last four are retained because they are commonly used in receipts. An organization that does not need those digits can mask them as well.

The same check can be wrapped in a small shell command for a local evidence review. The command below runs the script against a synthetic file and writes masked findings to a separate file. It uses only standard tools.

```bash
python pan_finder.py > synthetic-findings.txt
wc -l synthetic-findings.txt
```

Purpose: show how a discovery result can be captured as evidence without writing full account numbers to disk. Prerequisites: the Python script above and a shell. Installation: no installation beyond Python. Dependencies: none. Execution: run the two commands in a lab directory. Expected output format: the first command produces masked lines, and the second prints a count followed by the file name. Error handling: check that the script exits with status zero before trusting the count. Security considerations: the output file contains masked values only and should still be treated as sensitive. Limitations: a shell redirection does not encrypt the file, and the count is not proof of completeness. Testing method: run the command on a synthetic file with two known candidates and confirm that the count is two. Code validation status: NOT_TESTED.

Execution: save the file as `pan_finder.py` and run `python pan_finder.py`. Expected output format is one short line per candidate, with a synthetic line number and a masked value. Error handling: non-numeric characters are stripped before the checksum, and short or long strings are ignored. Security considerations: the script prints masked values only, and it is intended for a lab with invented data. Limitations: Luhn alone produces false positives, card numbers are not the only sensitive value, and a clean result does not prove that an environment is free of account data. Testing method: add a synthetic string that fails the checksum and confirm that it is not reported, then add a synthetic string that passes and confirm that it is reported in masked form. Code validation status: NOT_TESTED.

## How PCI DSS fits with other standards

PCI DSS is one standard in a larger family. A merchant that uses a validated point-to-point encryption solution may have fewer applicable PCI DSS requirements, but using the solution does not remove all obligations. A software vendor may follow the Secure Software Lifecycle standard, which addresses how software is designed and maintained. A hardware manufacturer may follow the point-of-sale device standards. The differences are explained in [[03-PCI-SSC-and-Related-Standards]].

The standard is organized into twelve requirements under six control objectives. The requirements cover network controls, secure configuration, stored data, data in transit, malware protection, secure software, access restriction, authentication, physical access, logging, testing, and policy. Each requirement is examined in notes 09 through 20 of this category.

> [!warning]+ Use synthetic data in every exercise
>
> Never place a real card number, verification code, or personal identification number in a lab, a script, a log file, or a note. Use values that are clearly invented and label them as synthetic.

## Limitations of this note

This note explains concepts in original words. It does not reproduce the standard. The exact requirement language, applicability dates, and validation rules belong to the official documents published by the PCI Security Standards Council. Payment brands and acquirers publish their own program rules, and those rules decide which validation artifacts an entity must submit. Readers should confirm program details with their acquirer.

## Related notes

- [[02-Cardholder-Data-and-Sensitive-Authentication-Data]] for the data elements and their handling rules.
- [[03-PCI-SSC-and-Related-Standards]] for the standards family and the role of the Council.
- [[05-Scope-and-Applicability]] for the boundaries of an assessment.
- [[09-Requirement-1-Network-Security-Controls]] for the first requirement.

## References

- [PCI SSC Standards Overview](https://www.pcisecuritystandards.org/standards/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI 3DS Core](https://www.pcisecuritystandards.org/standards/pci-3ds-core/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Who We Are](https://www.pcisecuritystandards.org/about-us/) — PCI Security Standards Council. Accessed 2026-11-27.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP Foundation. Accessed 2026-11-27.
