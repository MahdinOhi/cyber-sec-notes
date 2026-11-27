---
title: SAML Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, saml, single-sign-on, federation, xml]
url: https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf
related_modules: ["11-Identity-and-Access-Management", "07-Web-Security"]
---

# SAML Cheat Sheet

> [!info]+ Key idea
>
> SAML 2.0 is an XML-based standard for federated single sign-on. An identity provider sends a signed assertion to a service provider. Validate signatures, destinations, and conditions.

## 1. Topic and purpose

Security Assertion Markup Language, shortened to SAML, lets one site authenticate a user and another site trust that authentication. The first site is an Identity Provider, shortened to IdP. The second is a Service Provider, shortened to SP.

SAML is common in enterprise single sign-on. A user logs in once at the IdP and accesses many applications. The login details are not shared with each application.

SAML 2.0 is defined by OASIS. It uses XML assertions and signed messages. This cheat sheet covers the web browser SSO profile and the checks an SP must perform.

## 2. Background

SAML 1.x predates the widely used 2.0 version. Version 2.0 introduced a more compact assertion format and metadata. It remains common despite the growth of OIDC.

A SAML assertion contains statements about a subject. Statements may include authentication details and attributes. The IdP signs the assertion or the whole response. The SP verifies the signature before trusting it.

> [!important]+ XML security
>
> Parse XML safely. Disable external entity processing. Use a maintained library rather than manual string parsing.

## 3. Roles and flow

| Role | Description |
|---|---|
| Principal | The user |
| IdP | Authenticates the user and issues assertions |
| SP | Consumes assertions and grants access |
| Metadata | Configuration describing endpoints and keys |

```mermaid
flowchart TD
  A["User requests SP resource"] --> B["SP sends AuthnRequest to IdP"]
  B --> C["IdP authenticates user"]
  C --> D["IdP posts signed response to ACS"]
  D --> E["SP validates response"]
  E --> F["SP creates local session"]
```

The Assertion Consumer Service, shortened to ACS, is the SP endpoint that receives the response. The SP must validate before creating a session.

## 4. Message components

| Component | Purpose |
|---|---|
| AuthnRequest | SP asks IdP to authenticate |
| Response | Container from IdP |
| Assertion | Signed statements about the user |
| NameID | Identifier for the subject |
| AttributeStatement | User attributes such as email |
| Conditions | Time and audience restrictions |
| SubjectConfirmation | Proof that the bearer is the subject |

## 5. Syntax and commands

```text
 Illustrative signed assertion fragment:
<saml:Assertion ...>
  <saml:Issuer>https://idp.lab.local/metadata</saml:Issuer>
  <saml:Subject>
    <saml:NameID>labuser@lab.local</saml:NameID>
  </saml:Subject>
  <saml:Conditions NotBefore="..." NotOnOrAfter="...">
    <saml:AudienceRestriction>
      <saml:Audience>https://sp.lab.local/metadata</saml:Audience>
    </saml:AudienceRestriction>
  </saml:Conditions>
</saml:Assertion>
```

```bash
# Verify an XML signature with xmlsec1 in a lab.
xmlsec1 --verify --pubkey-cert-pem /labs/idp-cert.pem \
  --id-attr:ID urn:oasis:names:tc:SAML:2.0:assertion:Assertion \
  /labs/saml-response.xml

# Sign a synthetic XML document with a lab private key.
xmlsec1 --sign --privkey-pem /labs/lab-key.pem \
  --id-attr:ID urn:oasis:names:tc:SAML:2.0:assertion:Assertion \
  /labs/saml-response.xml
```

xmlsec1 flags vary by build and XML namespace. Check `xmlsec1 --help` and the official documentation. Treat any syntax you have not checked as `UNVERIFIED`. In practice, use your SAML library's validation API.

## 6. Parameters explained

`NotBefore` and `NotOnOrAfter` limit the assertion lifetime. `AudienceRestriction` names the intended SP. `InResponseTo` links the response to a request. `Destination` names the receiving endpoint. `IssueInstant` records when the message was created.

`NameID` identifies the subject. Its format may be transient, persistent, or an email address. Attribute statements carry user data. Only trust attributes from a signed assertion.

Signature wrapping is a known attack class. An attacker moves a valid signed element and injects other content. Use a library that resolves references by ID and validates structure.

## 7. Practical examples in an authorized lab

### Example A: inspect metadata

1. Set up a lab IdP and SP.
2. Download IdP metadata.
3. Record the entity id, endpoints, and certificate.
4. Confirm the SP uses the same values.

### Example B: inspect a response

1. Log in through the lab IdP.
2. Capture the SAML response in browser tools.
3. Decode the base64 value.
4. Identify the issuer, conditions, and attributes.

### Example C: test validation failure

1. Change the audience value in a synthetic response.
2. Confirm the SP rejects it.
3. Change a time condition outside the window.
4. Confirm rejection again.

## 8. Output format and interpretation

A SAML response is XML, often base64-encoded in a form POST. The decoded XML contains signed elements. A successful validation means the SP can trust the statements.

An error page from the SP usually names the failed check. Common messages mention signature, audience, or time. Read the SP log for detail.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Signature validation fails | Certificate mismatch | Update IdP metadata |
| Audience error | Wrong entity id | Use exact SP entity id |
| Assertion expired | Time window passed or clock skew | Synchronize clocks |
| `InResponseTo` mismatch | Request state lost | Preserve request id |
| RelayState lost | SP dropped parameter | Check SP configuration |
| XML parse error | Malformed or unsafe XML | Use a maintained parser |

## 10. Troubleshooting

Confirm metadata on both sides first. Check entity ids and certificates. Then check clock synchronization. Then check audience and destination. For `InResponseTo`, confirm the SP stores the request id until the response arrives.

If signature validation fails, confirm the signing certificate is current. IdPs may rotate certificates. Metadata should include the new key.

## 11. Security considerations

- Verify signatures on responses or assertions.
- Check audience, destination, and time conditions.
- Track request ids to prevent replay.
- Disable XML external entities.
- Use TLS on all endpoints.
- Do not trust unsigned attributes.
- Encrypt assertions when they carry sensitive data.

## 12. Limitations

SAML does not define authorization policy. It conveys authentication and attributes. It relies on XML parsing and signing correctness. Browser flows can break with strict cookie rules. Mobile apps often prefer OIDC.

## 13. A repeatable learning workflow

1. Deploy a lab IdP and SP.
2. Exchange metadata.
3. Log in and capture the response.
4. Decode and read the assertion.
5. Verify the signature with a library.
6. Test audience and time failures.
7. Record each validation step.

## 14. Comparison: SAML and OIDC

SAML uses XML and signed assertions. OIDC uses JSON and JWTs. SAML is common in enterprise SSO. OIDC is common in consumer and mobile apps. Both support federation and single sign-on.

## 15. Key terms

An assertion is a signed statement. An IdP authenticates users. An SP consumes assertions. Metadata describes entities. An ACS receives responses. A NameID identifies a subject.

An audience is the intended recipient. RelayState carries SP state. Replay means reusing an old response. Use these terms in a federation review.

## 16. Study questions

Question: What does an SP validate first? Answer: It confirms the message structure and signature before reading claims.

Question: Why check audience? Answer: An assertion for another SP must not be accepted.

Question: What is `InResponseTo`? Answer: A link to the original request. It prevents replay.

Question: Why disable XML external entities? Answer: They can leak local files or cause denial of service.

Question: Is a NameID always an email? Answer: No. It has a format that must be interpreted.

## 17. Summary

SAML provides federated single sign-on through signed XML assertions. Learn the roles, metadata, and validation steps. Use a safe XML library and check signature, audience, time, and request linkage. Test with a lab IdP and synthetic users.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The SAML topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to SAML and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise SAML. It keeps the exercise safe and repeatable.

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

The SAML material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

Keep a short record of each SAML exercise. Write the date, the lab target, the exact command, and one sentence explaining the result. This record becomes your own reference. It is more useful than a copied guide because it reflects what you actually observed.

When you return to a topic after several weeks, read your record before you read the cheat sheet. Try to predict the command from memory. Then check the table in this note. The gap between your prediction and the real command shows what needs review. Focus on that gap instead of rereading everything.

Share findings carefully. A lab report may contain addresses, file paths, or generated values. Remove anything that identifies a real system. Keep synthetic examples when you explain an idea to another learner. Accuracy and privacy both matter in security work.

Finally, remember that tools change. A flag that works today may be renamed. The official references at the end of this note are the source of truth. Recheck them when you upgrade software or when a command behaves differently from the example shown here.


## Prerequisites

Deploy a lab identity provider and service provider. Exchange metadata between them. Use synthetic user accounts. Confirm both systems share the same clock source and that TLS is enabled on every endpoint.

## References

- [SAML 2.0 Core Specification](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. Accessed 2026-11-27.

Related vault paths: `11-Identity-and-Access-Management/`, `15-References-and-Resources/Cheat-Sheets/OIDC-Cheat-Sheet.md`, `15-References-and-Resources/Cheat-Sheets/Certificates-Cheat-Sheet.md`.
