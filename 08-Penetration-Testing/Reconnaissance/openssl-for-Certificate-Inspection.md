---
title: openssl for Certificate Inspection
aliases:
  - openssl Certificate Recon
  - X.509 Inspection
tags:
  - penetration-testing
  - reconnaissance
  - certificates
  - tools
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Tools and Techniques
difficulty: intermediate
---

# openssl for Certificate Inspection

> [!info]+ Key idea
>
> `openssl` is a command line toolkit for cryptography. In reconnaissance it reads X.509 certificates from a file or a live TLS connection and prints names, issuers, dates, and extensions.

> [!warning]+ Authorization boundary
>
> Inspect certificates from owned hosts or authorized targets. A live connection is an active action and creates logs. Do not use certificate details to access a system or to bypass a control.

---

## 1. Fundamentals

`openssl` is a software library and command line tool for cryptographic operations. Its `s_client` subcommand opens a TLS connection. Its `x509` subcommand parses and prints certificate fields. A tester uses the two together to inspect the certificate presented by an owned host.

The purpose in reconnaissance is to read certificate evidence. A certificate binds a name to a public key. It contains a subject, an issuer, a validity window, and extensions. The subject alternative name extension lists the DNS names covered. A tester uses those names to confirm discovery leads. [[Certificate-Transparency]] explains the public log side.

`openssl` is installed by default on most Linux and macOS systems. On Windows it may be installed through a package manager or used from a lab virtual machine. A tester verifies the version because subcommand syntax varies between major versions. No elevated privileges are needed.

The tool supports offline inspection too. A tester can save a certificate to a file and parse it later. Offline parsing is passive. A live `s_client` connection is active. A tester records which mode was used.

Full cryptography tool documentation belongs to `05-Linux-and-Ethical-Hacking-Tools/`. This note covers certificate inspection for reconnaissance.

---

## 2. Core theory

An X.509 certificate has a defined structure. The version field states the format. The serial number identifies the certificate within an authority. The signature algorithm states how the certificate was signed. The issuer names the authority. The validity window holds a not before and a not after date. The subject names the holder. The subject public key info holds the key. Extensions add details.

Extensions matter most for reconnaissance. The subject alternative name extension holds DNS names, addresses, and other identifiers. The basic constraints extension says whether the certificate is a certificate authority certificate. The key usage extension states permitted uses. The extended key usage extension states purposes such as server authentication. The authority information access extension points to issuer data. A tester reads the extensions that support a claim.

The common name field is legacy. Modern validation uses the subject alternative name extension. A tester reads all names in that extension. A wildcard entry covers one label only. A tester records the wildcard literally.

Certificate chains matter. A server presents a leaf certificate and may present intermediate certificates. A tester reads the chain to understand the issuer. A tester does not treat a chain as proof of the server's configuration on all paths.

Certificate transparency receipts may appear as an extension. A tester can read them to learn which logs accepted the precertificate. That supports the timeline built from log queries. [[theHarvester-and-crt.sh]] covers a log query tool.

Validation is separate from inspection. A certificate may be expired, self signed, or issued for a different name. `openssl` can report verification results. A tester records the result as an observation. A tester does not exploit a certificate problem in this phase.

```mermaid
flowchart TD
  A["Live connection or file"] --> B["Read certificate"]
  B --> C["Read subject and issuer"]
  C --> D["Read validity window"]
  D --> E["Read subject alternative names"]
  E --> F["Read selected extensions"]
  F --> G["Record fields"]
```

The diagram shows the reading order. A tester records all fields before stating a conclusion.

---

## 3. Technical internals

The `s_client` subcommand opens a connection to a host and port. A tester supplies the host and port. A tester also supplies a server name indication value when the host serves several certificates. Without it, the server may present a default certificate. A tester records the server name used.

The `x509` subcommand reads a certificate and prints selected fields. A tester can request the subject, the issuer, the dates, the serial number, or the full text. A tester can request specific extensions. A tester uses focused flags for readable evidence.

Input formats differ. A live connection returns a certificate in a encoded form. A saved file may be in a binary or text encoding. A tester uses the correct input flag. A tester records the encoding when storing a file.

Output parsing needs care. Distinguished names appear in a compact form with identifiers. A tester reads the common name and organisation fields where present. Dates appear in a fixed format. A tester records the exact strings.

Verification checks a chain against trusted roots. A tester may see a verification error for a lab certificate that is self signed. That is expected in a lab. A tester records the error and does not treat it as a finding on a public host without more evidence.

Certificate fingerprints are hashes of the certificate bytes. A tester records a fingerprint when comparing a live certificate with a log entry. Two certificates with the same fingerprint are identical. That is a reliable de-duplication key.

Certificate pinning and transparency receipts are advanced topics. A tester records their presence. A tester does not attempt to bypass them.

```mermaid
flowchart TD
  A["Certificate"] --> B["Subject alternative names"]
  A --> C["Issuer"]
  A --> D["Validity dates"]
  A --> E["Fingerprint"]
  B --> F["Name inventory"]
  C --> G["Issuer record"]
  D --> H["Timeline"]
  E --> I["De-duplication key"]
```

The diagram shows how fields feed evidence. A tester records each field with a source.

---

## 4. Practical implementation

Purpose: inspect the certificate presented by an owned host. Installation: use the system package or a lab virtual machine. Privileges: none. Syntax: `openssl s_client [options] -connect host:port` piped to `openssl x509 [options]`.

Important options include a server name indication value, a flag to ignore a verification error in a lab, an input format flag, and output flags for subject, issuer, dates, and extensions. A tester reads the local manual page for exact syntax.

```bash
# Inspect a certificate from an owned host.
openssl s_client -connect lab.example.test:443 -servername lab.example.test </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# Read subject alternative names.
openssl s_client -connect lab.example.test:443 -servername lab.example.test </dev/null 2>/dev/null | openssl x509 -noout -ext subjectAltName

# Inspect a certificate saved to a file.
openssl x509 -in lab-cert.pem -noout -text
```

The first command reads core fields. The second reads subject alternative names. The third parses a saved certificate. All target an owned host or file. The first two open a connection, so they are active.

Expected output includes a subject line, an issuer line, two date lines, and a list of DNS names. A tester records exact values. A tester does not invent names that are not present.

Interpretation follows the field meanings. A subject alternative name is a name covered by the certificate. An issuer identifies the authority. Dates describe the validity window. A wildcard is recorded literally. A tester does not claim reachability from a certificate.

Common errors include a connection refusal, a verification error for a lab certificate, a wrong server name indication value, and a parsing error for a wrong file format. A tester records the exact error and checks the inputs.

Limitations include default certificates on shared hosts and chains that differ by client. A tester states that the observed certificate is the one presented to that connection.

Defensive relevance is practical. An organisation can review its certificates for accurate names, correct chains, and appropriate validity windows. It can monitor certificate logs for unexpected issuance. A tester can recommend those controls.

---

## 5. Advanced practice

Enterprise certificate review is part of inventory management. A tester collects the certificate from each in-scope host and stores subject alternative names and fingerprints. A script compares live certificates with certificate log records. A mismatch may indicate a private certificate or a stale log entry. [[Reconnaissance-Data-Correlation]] explains scoring.

Offline analysis supports evidence handling. A tester saves a certificate to a file during collection and parses it later. The raw file is evidence. A tester never edits it. A tester writes parsed fields separately.

Chain analysis reveals intermediate authorities. A tester records the intermediate issuer. A change of intermediate may indicate a provider migration. A tester does not probe the authority's systems.

Wildcard handling needs discipline. A tester records a wildcard name without expanding it. A wildcard covers one label. A tester does not claim that deeper names are covered.

Correlation joins certificate names to DNS. A name in a certificate that does not resolve is a historical lead. A name that resolves and is in the certificate is stronger. [[Subdomain-Discovery]] explains verification.

Trade-offs involve connection count and detail. One connection with focused flags gives the needed fields. A full text dump gives more but is harder to read. A tester uses focused flags for evidence and full text only for investigation.

> [!important]+ Evidence rule
>
> Record the host, the port, the server name indication value, and the time beside a certificate observation. Without them the evidence is hard to reproduce.

---

## Guided lab exercise

The objective is to inspect a certificate from an owned host. Prerequisites are `openssl` and a lab host with TLS. Store raw output in a lab folder.

Follow these steps. First, connect to the owned host and print subject, issuer, and dates. Second, print subject alternative names. Third, save the certificate to a file. Fourth, print the fingerprint. Fifth, query a certificate log for the same name. Sixth, compare the live names with the log names. Seventh, write a claim with the host, port, server name, and time. Eighth, note any historical name that does not resolve.

Expected observations include several DNS names, an issuer, a validity window, and possibly a wildcard. A log entry may contain names that are not in the live certificate. All outcomes are normal.

Interpretation stays narrow. State what the certificate covers. State what the log recorded. State the difference. Do not claim reachability from a name.

Cleanup is read-only. Delete the saved certificate after the claim is stored. Restore nothing.

## Command reference table

| Aspect | Detail |
|---|---|
| Main subcommands | `s_client`, `x509` |
| Default port | 443 for HTTPS |
| Key field | Subject alternative name |
| Key identifier | Certificate fingerprint |
| Mode | Live connection is active, file parse is passive |
| Privileges | None |

## Field reference

### What this note is for

openssl certificate inspection supports one part of reconnaissance: read X.509 fields from a file or a live TLS connection. The tester applies it to owned hosts, authorized targets, and lab certificate files. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are live TLS handshakes, saved certificate files, and certificate logs. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, confirm the host and port are in scope. Second, connect with a server name indication value. Third, read subject, issuer, and dates. Fourth, read subject alternative names. Fifth, record a fingerprint for comparison. Sixth, store fields with host, port, and time. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a subject name, an issuer, a validity window, and a fingerprint. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. a connection refusal blocks the read, a wrong name returns a default certificate, a parse error means a wrong format, and a lab verification error is expected. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. default certificates on shared hosts and chains that differ by client. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. keep certificate names accurate, use correct chains, and monitor logs for unexpected issuance. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does openssl certificate inspection answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[Certificate-Transparency]] and [[curl-for-Reconnaissance]].

## Error walkthrough

An error is a result that needs interpretation. A tester never converts an error into a negative claim. The following four cases are common. Each one has a cause, a response, and a limit that must be recorded.

### Case 1: a connection refusal blocks the read

The observed event is a connection refusal blocks the read. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an input that does not match the source naming rules. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is pause the run, correct the input, and repeat once. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the source did not answer, so absence is not established. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 2: a wrong name returns a default certificate

The observed event is a wrong name returns a default certificate. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a source that enforces a request budget. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is stop the run and wait for the stated reset window. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the observation describes one resolver view at one time. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 3: a parse error means a wrong format

The observed event is a parse error means a wrong format. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an infrastructure setting that changes the observed value. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is record both the original and the repeated observation. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the result may be historical and needs verification. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 4: a lab verification error is expected

The observed event is a lab verification error is expected. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a configuration that was copied from a different context. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is refer the item to the client when it falls outside scope. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the item is a lead and is not added to the asset inventory. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

These cases share one habit. Record the error before you interpret it. A tester who records the raw response can revisit the decision later. A tester who discards the response loses the ability to explain the gap. This habit is part of the discipline described in [[Reconnaissance-Documentation]].

## Common mistakes

- Reading only the common name field.
- Expanding a wildcard into guessed names.
- Omitting the server name indication value.
- Treating a verification error as a vulnerability.
- Forgetting to record the observation time.

## Defensive perspective

Keep certificate names accurate. Use correct chains and reasonable validity windows. Monitor logs for unexpected issuance. Remove internal names from public certificates. These controls reduce both exposure and confusion.

## References

- [OpenSSL command line documentation](https://docs.openssl.org/master/man1/openssl/) — OpenSSL project. Current documentation. Accessed 2026-11-26.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — RFC Editor. May 2008. Accessed 2026-11-26.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — RFC Editor. August 2018. Accessed 2026-11-26.
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — RFC Editor. December 2021. Accessed 2026-11-26.
- [RFC 6125: Representation and Verification of Domain-Based Application Service Identity](https://www.rfc-editor.org/rfc/rfc6125) — RFC Editor. March 2011. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
