---
title: Requirement 4 — Encryption in Transit
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - requirement-4
  - tls
  - cryptography
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI DSS v4.0.1 document library
---

# Requirement 4 — Encryption in Transit

Requirement 4 protects account data while it travels across networks that the organization does not control. A card number moving from a browser to a web server, from a terminal to a gateway, or between data centers can be intercepted if it is not protected. This note explains the objective, the risk, the technical expectations, and the evidence that supports an assessment. Normative requirement text and testing procedure identifiers are not reproduced.

> [!info]+ Key idea
>
> Encrypt cardholder data whenever it crosses an open, public network. Use strong protocols, trust only validated certificates, and retire weak cryptography everywhere it still appears.

## Objective

The objective is to protect cardholder data with strong cryptography during transmission over open, public networks. The internet is the obvious example. Public wireless networks, partner links over shared infrastructure, and any network that an untrusted party can observe also count.

The requirement also covers the keys and certificates used for that encryption. A trusted key and certificate inventory helps the organization know which certificates it relies on and when they expire. Untrusted keys should not be accepted from parties that have not been verified.

## Risk addressed

Network interception is easier than many people assume. A user on the same wireless network can capture traffic. A compromised router can redirect a connection. A rogue access point can imitate a legitimate one. Without encryption, an observer reads the card number directly. With weak or misconfigured encryption, the observer may still succeed.

Common weaknesses include an outdated protocol, a weak cipher suite, a certificate that is not validated, a self-signed certificate accepted without verification, and a mixed page where some resources load without encryption. Web skimming code can also exfiltrate data through an encrypted session, which is why script control matters in payment pages. Encryption protects the channel; it does not prove that the endpoint is trustworthy.

## What the requirement asks for in our own words

At a practical level the organization must do the following.

Use strong cryptography for transmissions that cross open, public networks. Modern versions of Transport Layer Security, shortened to TLS, are the normal choice for web and application traffic. Older protocols and weak ciphers should be disabled.

Validate certificates. A client should trust certificates only from recognized authorities or from an explicitly trusted internal authority. Certificate host names should match the service. Expired certificates should be replaced.

Manage trusted keys and certificates. Keep an inventory of the certificates used for payment flows, including owners and expiry dates. Remove trust in keys and certificates that are no longer needed.

Protect wireless transmission. Use strong wireless security on networks that carry payment traffic. Keep payment wireless separate from guest access.

Avoid sending account data by unsafe channels. Email, chat messages, and file transfers without encryption are poor choices for account data.

Check point-to-point encryption paths. Where a validated encryption solution is used, confirm that data is encrypted at capture and decrypted only in the approved environment. The solution is described in [[03-PCI-SSC-and-Related-Standards]].

## Technical components and interactions

```mermaid
flowchart TD
  A["Browser or terminal"] --> B["TLS handshake"]
  B --> C["Certificate validation"]
  C --> D["Negotiated strong cipher"]
  D --> E["Encrypted payment request"]
  E --> F["Gateway or application"]
  F --> G["Decryption in trusted environment"]
  G --> H["Authorization"]
```

The diagram shows the essential steps. The client and server negotiate a protocol and cipher. The client validates the certificate. The request is encrypted in transit and decrypted only at the trusted endpoint. If any step is weak, the channel is not trustworthy.

A modern configuration prefers current TLS versions and strong authenticated encryption. Legacy protocols should be disabled on both servers and clients. Cipher suites that do not provide authenticated encryption, or that rely on obsolete algorithms, should be removed. The exact protocol and cipher expectations belong to the current standard and to recognized industry guidance.

Certificate validation is a client-side responsibility. A browser warns when a certificate is invalid. An application that calls an application programming interface must perform the same check in code. A common developer mistake is to disable certificate verification to make a test work. That setting must never reach production.

## Wireless and point-to-point encryption

Wireless networks that carry payment traffic need their own design. A payment terminal using wireless should connect to a dedicated network with strong authentication and encryption. Guest users should be on a separate network with no route to payment systems. A shared pre-shared key used by many devices is difficult to manage and should be replaced with per-device credentials where the equipment supports it. Test from a guest device to confirm that payment addresses are unreachable.

Point-to-point encryption changes where decryption occurs. Card data is encrypted in the terminal and decrypted inside the solution provider's secure environment. The merchant network carries ciphertext. This reduces the data the merchant holds and can reduce the number of applicable requirements. It does not remove the need to protect the encryption path. A criminal who replaces a terminal or tampers with the device can capture data before encryption. Physical inspection and device inventory therefore support this control.

When evaluating a point-to-point encryption solution, confirm three things. The solution should appear in the PCI SSC listing. The deployment should match the validated design. The decryption point should sit with the provider, not inside the merchant environment. A solution that decrypts on a merchant server does not give the same protection. The merchant should keep the solution documentation and the date of the listing check as evidence.

## Certificate lifecycle and trust inventory

Certificates have a lifecycle. A certificate is requested, issued, installed, monitored, renewed, and retired. Each stage needs an owner. A request should name the host name and the business purpose. Issuance should come from an approved authority. Installation should include validation of the chain. Monitoring should alert before expiry. Renewal should be tested. Retirement should remove the old certificate from trust stores where it is no longer needed.

A trust inventory records which certificate authorities and keys the organization accepts. It should include public authorities used for web services and internal authorities used for service-to-service traffic. An unknown authority in a trust store is a risk because it could issue a certificate that a client would accept. Review the inventory on a defined cycle and remove entries without an owner.

Certificate pinning is a stronger client-side technique where the client expects a specific certificate or public key. It can prevent a fraudulent certificate from being accepted, but it complicates renewal. Use it only where the operational process supports it. An application that pins a certificate and fails to update it will stop working when the certificate renews.

Service-to-service traffic inside a cloud environment also needs certificate management. A short-lived certificate issued automatically can reduce the risk of a stolen key. The issuance service becomes a critical dependency and must be protected and monitored. The same principle applies: strong encryption depends on protected keys.

## Evidence quality and process integration

Evidence for this requirement should describe each flow and the protection applied to it. A flow inventory with columns for source, destination, protocol, and owner is a useful starting point. Add columns for the configuration source, the last test date, and the certificate expiry. The inventory then doubles as a management register.

A configuration export should be attributable. Include the host name, the date, and the tool that produced it. A scan result should show the tested address and the observed protocol behavior. A certificate inventory should show the issuer and expiry. A record that says encryption is enabled without these details is difficult to verify.

Integrate checks into the change process. When a service is deployed, the pipeline should verify the protocol configuration and the certificate. When a certificate is renewed, the change ticket should record the new expiry date. When a wireless network is added, the network team should record its segment and route. These small records build a reliable evidence set over time.

## Implementation guidance

1. Inventory every flow that carries account data across a public network. Include browser to web server, application to gateway, service to service, and terminal to processor.
2. Record the protocol and cipher configuration for each endpoint. Disable outdated protocols and weak ciphers.
3. Maintain a certificate inventory with host names, issuers, owners, and expiry dates. Renew before expiry.
4. Enforce certificate validation in every client application. Reject code that disables verification.
5. Separate payment wireless from guest wireless and apply strong authentication and encryption.
6. Prohibit account data in email and chat. Provide a secure alternative for support processes.
7. If using point-to-point encryption, confirm that the solution is listed and that the merchant does not receive readable data.
8. Test configurations from outside the environment after changes and on a defined cycle.
9. Keep scan results and configuration exports as evidence.

Configuration should be centralized. A single TLS configuration applied through an image or a load balancer is easier to maintain than settings scattered across applications. Automated checks can compare live settings with the approved configuration. A service that downgrades its settings after an update is caught by the check.

## Relevant systems

Systems include web servers, load balancers, reverse proxies, payment gateways, application programming interface clients, terminals, wireless access points, virtual private network gateways, message queues that cross networks, and monitoring systems that carry payment events. Certificate authorities and certificate management platforms are also in scope because they issue and store the trust material.

Third-party services matter. A payment page hosted by a provider still reaches the merchant through a browser. A merchant that embeds a provider's script must understand where the script loads from and how it is protected. The security of the whole flow depends on both parties.

## Evidence to collect

Useful evidence includes a flow inventory, configuration exports that show enabled protocols and ciphers, certificate inventories, renewal records, scan results from an external tool, wireless configuration exports, point-to-point encryption solution documentation, and records of configuration reviews.

A configuration export should identify the host and date. A scan result should show which protocols and ciphers were accepted. A certificate inventory should show expiry dates and owners. Evidence should cover every flow in the inventory, not only the public website.

## How testing works conceptually

An assessor examines the flow inventory and configurations, inspects certificates, and may run external tests against public endpoints. The assessor might ask whether an outdated protocol is accepted or whether a weak cipher is enabled. Exact testing procedure identifiers are not reproduced here.

Internal testing can use a scanner or a scripted check against each endpoint. Run the check after configuration changes. Keep dated results. A check that shows a weak protocol still accepted should open a remediation ticket.

## Common findings

Common findings include an outdated protocol still enabled for compatibility, a weak cipher suite, an expired certificate, a certificate inventory that omits internal services, code that disables certificate validation, guest wireless that can reach payment systems, account data sent by email, and a point-to-point encryption deployment that decrypts inside the merchant environment.

Another pattern is a load balancer configured correctly while an older backend server still accepts weak settings. A third is a test certificate left in production. A fourth is a certificate that expires because nobody owned renewal.

## Remediation

Remediate by changing the configuration at every endpoint in the flow. Disable weak protocols and ciphers. Renew certificates and assign an owner. Fix clients that skip validation. Separate wireless networks. Replace unsafe channels with approved ones. If a point-to-point encryption solution decrypts too early, correct the architecture or stop relying on it for scope reduction.

After changes, re-test from outside and keep the result. Remove obsolete certificates from trust stores. Update the inventory. Track the completion with dates. Where an old system cannot support a strong protocol, isolate it, restrict its use, and plan replacement. A documented exception with a compensating control is better than an undisclosed weak setting.

## Practical example: checking a lab endpoint

Purpose: show how to inspect the protocol and certificate presented by a lab service. Prerequisites: Python 3.8 or later and a local test endpoint that you control. Installation: no third-party packages. Dependencies: the standard library. The example uses a synthetic host name and performs no payment activity.

```python
import ssl
import socket

HOST = "lab.example.invalid"
PORT = 443

def inspect(host, port):
    context = ssl.create_default_context()
    with socket.create_connection((host, port), timeout=5) as raw:
        with context.wrap_socket(raw, server_hostname=host) as tls:
            version = tls.version()
            cert = tls.getpeercert()
            subject = cert.get("subject", ())
            print("negotiated:", version)
            print("certificate present:", bool(cert))
            print("subject entries:", len(subject))

if __name__ == "__main__":
    try:
        inspect(HOST, PORT)
    except OSError as error:
        print("lab endpoint unavailable:", type(error).__name__)
```

Explanation: the default SSL context validates certificates. A connection to a service with an invalid certificate fails rather than silently continuing. The function prints the negotiated protocol version and a simple certificate summary. It does not print a card number or any sensitive value.

Execution: run `python tls_check.py` against a lab service that you control. Expected output format: three lines showing the protocol, whether a certificate was presented, and the number of subject entries. Error handling: an unreachable endpoint or an invalid certificate produces a short error line. Security considerations: never point the script at a production payment service without authorization, and never disable verification to make it succeed. Limitations: the script does not list cipher suites and does not evaluate certificate strength in detail. Testing method: point it at a lab service with a self-signed certificate and confirm that verification fails rather than succeeds. Code validation status: NOT_TESTED.

## Operational considerations

Certificate expiry is a predictable failure. A certificate that expires on a public payment endpoint can stop transactions and damage trust. Track expiry dates in a register with alerts well before the date. Assign an owner to each certificate. Automate renewal where the platform supports it. Test the renewed certificate before the old one expires.

Protocol configuration changes should be rolled out carefully. Disabling an old protocol can break a legacy client. Inventory clients first. If a legacy terminal requires an old protocol, isolate it, document the exception, and plan replacement. A weak setting that nobody knows about is worse than a documented exception with a plan.

Encryption does not solve endpoint compromise. A web skimmer runs inside the browser page and sends data through an encrypted session. Script control, code review, and monitoring are separate controls. Requirement 6 and Requirement 11 cover that side.

## Common protocol weaknesses explained

Understanding why a setting is weak helps engineers avoid superficial fixes. An obsolete protocol may lack authenticated encryption or contain known design flaws. An attacker can force a downgrade to that protocol if the server still accepts it, even when the server prefers a modern one. Disabling the old protocol is the fix, not merely preferring the new one.

A weak cipher may use a small key, an obsolete block mode, or no authentication. Without authentication, an attacker can modify ciphertext in ways that change plaintext. Authenticated encryption detects modification. A configuration that lists a long set of ciphers increases the chance that one weak option is negotiated. Keep the list short and modern.

A certificate that does not match the host name should be rejected. A certificate for one service used on another host indicates either a configuration error or an attempt to impersonate. A client that ignores the mismatch defeats the purpose of the certificate. There is no acceptable production reason to disable this check.

A mixed-content page loads some resources over an unencrypted connection. A script loaded over an unencrypted connection can be replaced in transit. The page then runs attacker-controlled code that reads the payment form. The fix is to serve every resource over encryption, not only the form submission.

A virtual private network protects a link between two known points. It does not protect a browser connecting to a public website. Engineers should match the control to the flow. Using both is common. Neither removes the need for certificate validation at the application layer.

## Questions readers often ask

Does TLS 1.3 replace all older versions? Modern configurations prefer current versions, but compatibility decisions depend on clients. The standard expects strong cryptography. Check the current document and disable protocols that are no longer acceptable.

Is a virtual private network enough for public network transmission? It can protect a specific link, but it does not replace TLS for a public website. Use the control that fits the flow.

Does encryption at rest satisfy this requirement? No. Stored data and data in transit are separate outcomes. Requirement 3 covers storage.

Can a self-signed certificate be used? Internally, when the client explicitly trusts the issuing authority and validation is enforced. On a public site, a certificate from a recognized authority is normal.

## Limitations and trade-offs

This note does not quote normative requirement text or testing procedure identifiers. Protocol and cipher names are examples of modern practice. The current standard and recognized guidance decide what is acceptable. Strong cryptography cannot protect a flow if the endpoint is compromised.

Compatibility is the main trade-off. Older terminals may not support modern protocols. The right approach is to identify them, isolate them, and replace them on a plan. An undocumented permanent exception is a finding waiting to happen.

The example host name is reserved for documentation and does not resolve. The script is a learning aid. A production assessment uses authorized test targets and approved scanning tools. The protocol names in this note are examples; the current standard and recognized guidance decide which versions and ciphers are acceptable. Confirm the expectation with the assessor before declaring a configuration compliant. A documented decision about protocol choice is useful evidence. It shows that the organization understood the compatibility trade-off and made a deliberate choice. An undocumented setting looks accidental, even when it is correct.

The certificate inventory should include services that are not public. Internal application programming interfaces, service-to-service calls, and management consoles also depend on trust material. A common gap is a public website with a current certificate and an internal service with an expired one. The internal service may carry payment data between systems. Include it in the same inventory and review the dates together.

## A short case study

A fictional retailer runs a checkout page served from its own servers. The page loads a tag manager, an analytics script, and a fraud tool. The main form submits over a current encrypted protocol. A scheduled job fetches the page and compares its scripts with the approved list. One week the job reports a new script from an unfamiliar domain. The team investigates and finds that a marketing tag was added through the tag manager without review. The tag does not read the form, but it could be changed later to do so. The team removes it, adds a rule that restricts script origins, and records the incident.

The case shows why transmission protection and script control belong together. The channel was strong. The page was the weak point. A design that assumes encryption alone protects account data misses this path.

A second case involves a legacy terminal that cannot negotiate a modern protocol. The organization isolates the terminal on a dedicated network, limits its destinations to the processor, monitors its traffic, and plans replacement. The exception has an owner and a date. An assessor sees a managed risk rather than an undisclosed weak setting.

## Testing in a lab without real data

A safe lab for transmission testing uses invented services and synthetic values. A local web server with a self-signed certificate lets a team practise certificate validation. A script can confirm that a client rejects the certificate before it is trusted. A second service with an expired certificate shows the failure path. None of this requires payment data.

Test results should be recorded in the same format used for production checks. Include the target, the date, the tool, and the observed result. A lab exercise is not evidence for the production environment, but it shows that the team knows how to perform the check. That knowledge matters when a real configuration change is made.

## Related requirements and notes

Requirement 3 protects stored data. Requirement 6 addresses secure software and payment page scripts. Requirement 11 tests configurations. See also [[02-Cardholder-Data-and-Sensitive-Authentication-Data]], [[11-Requirement-3-Protect-Stored-Account-Data]], and [[24-TLS-and-Key-Management]].

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [RFC 8446, TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) — Internet Engineering Task Force. Accessed 2026-11-27.
- [NIST SP 800-52 Revision 2](https://csrc.nist.gov/pubs/sp/800/52/r2/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [OWASP Transport Layer Protection Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [PCI SSC Glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
