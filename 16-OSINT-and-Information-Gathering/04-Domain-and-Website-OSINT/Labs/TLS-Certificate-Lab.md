---
title: TLS Certificate Lab
aliases:
  - Certificate Inspection Lab
tags:
  - osint
  - tls
  - certificates
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# TLS Certificate Lab

> [!info]+ Key idea
>
> This lab inspects the certificate presented by a host you own and compares it with a public certificate log entry. The exercise separates what a server presents from what a log records.

Use a host you control. A direct TLS connection appears in that host's logs. Do not point this lab at a third-party service.

## Objective

After this lab you can:

1. Fetch a certificate chain with `openssl s_client` using the correct server name.
2. Read subject, issuer, validity dates, and subject alternative names.
3. Compare a served certificate with a logged certificate by serial number.
4. Explain why a logged certificate may differ from a served certificate.
5. Write a finding that states exactly what was observed and what was not tested.

The research question is: does the certificate served by my host match the certificate recorded in a public log for the same name?

## Difficulty

Intermediate. You should understand basic public key concepts and be comfortable in a terminal. Expect 60 to 90 minutes.

## Prerequisites

- A host you own that serves HTTPS on port 443, or a local lab server with a certificate.
- A domain name that resolves to that host.
- `openssl` and `curl` available in your shell.
- Reading of [[TLS-Certificate-Inspection]] and [[Certificate-Transparency]].

> [!note]+ No owned host
>
> If you have no host, create a local lab with a self-signed certificate on a virtual machine. State clearly that the chain will not validate against public roots. The field-reading steps still work.

## Required Tools

| Tool | Purpose | Installation |
|---|---|---|
| `openssl` | Fetch and decode certificates | Preinstalled on Linux and macOS |
| `curl` | Quick TLS view | Preinstalled on many systems |
| `dig` | Confirm the name resolves | `bind-utils` or `bind` |
| Public log search service | Read logged certificates | Web access |
| Python 3 | Optional field reader | Preinstalled |
| Text editor | Evidence log | Any editor |

No scanner is needed. The lab uses ordinary client tools.

## Environment Setup

1. Create a folder named `tls-lab` and a file named `evidence.md` in it.
2. Set variables for the host and the port.

```bash
export LAB_HOST="www.example.com"
export LAB_PORT="443"
mkdir -p tls-lab
cd tls-lab
```

Replace the host with your own. Keep the server name and the connection address distinct if they differ. A content delivery network may require a specific address. Ask your provider for the correct target before testing.

3. Confirm DNS resolution.

```bash
dig +short "$LAB_HOST"
```

Expected output is one or more addresses. An empty result means the name does not resolve. Stop and fix that before continuing.

## Scope and Authorization

> [!warning]+ Scope
>
> Connect only to a host you own or administer. Do not test third-party hosts. Do not attempt to access paths other than a normal request to the root page. Do not use results to find vulnerabilities or private information. Keep the log search passive.

Allowed: one TLS handshake with your own host, a normal header request, and public log queries. Not allowed: port scanning, certificate fuzzing, login attempts, and probing discovered names.

## Procedure

1. Write the research question and the time in `evidence.md`.
2. Confirm that the name resolves.
3. Fetch the certificate chain with `openssl s_client`, setting the server name.
4. Save the raw output to a file.
5. Extract subject, issuer, dates, and names from the leaf certificate.
6. Note the verification line and any error.
7. Query a public log search service for the same name.
8. Select the most recent logged certificate and compare serial numbers.
9. Run a quick `curl` header request and note the certificate summary.
10. Write a finding and a limitation statement.

Steps 3 and 7 use different methods. Step 3 is direct interaction. Step 7 is passive. Label them separately in the evidence log.

## Commands and Code

### Fetch the chain

```bash
openssl s_client -connect "$LAB_HOST:$LAB_PORT" -servername "$LAB_HOST" -showcerts </dev/null > chain.txt
```

`-connect` sets the address and port. `-servername` sets Server Name Indication so the host sends the intended certificate. `-showcerts` prints every certificate in the chain. Redirecting input from `/dev/null` lets the command exit. Expected result is a file with certificate blocks and a verification section. No terminal output should appear. If the command reports an error before writing the file, check that the host resolves and that port 443 is open on your own host.

### Read leaf fields

```bash
openssl s_client -connect "$LAB_HOST:$LAB_PORT" -servername "$LAB_HOST" </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -serial -ext subjectAltName
```

The pipe sends only the first certificate into `x509`. `-noout` suppresses the encoded certificate. Each flag selects one field. Expected output is a short block with a subject line, an issuer line, two dates, a serial number, and a list of names. An empty extension section means no subject alternative name was found.

### Quick header view

```bash
curl -vI "https://$LAB_HOST/" 2>&1 | head -n 40
```

The `-v` flag shows connection details. `-I` requests headers only. Expected output includes a certificate subject and issuer line near the top. This command performs a direct request to your own host.

### Search a public log

```bash
curl -sS "https://crt.sh/?q=$LAB_HOST&output=json" | python -m json.tool | head -n 80
```

The `q` parameter holds the name. Expected output is a JSON array of certificate records. Fields include a common name, a name value list, a logged time, and a serial number. A slow response is normal. Do not repeat rapidly.

### Optional Python field reader

```python
import socket
import ssl
import os

host = os.environ["LAB_HOST"]
context = ssl.create_default_context()
with socket.create_connection((host, 443), timeout=10) as raw:
    with context.wrap_socket(raw, server_hostname=host) as tls:
        cert = tls.getpeercert()
        print("subject:", cert.get("subject"))
        print("issuer:", cert.get("issuer"))
        print("valid:", cert.get("notBefore"), cert.get("notAfter"))
        print("names:", cert.get("subjectAltName"))
```

`create_default_context` uses system trust settings. `wrap_socket` performs validation. `getpeercert` returns a dictionary. Expected output is four short lines. An `SSLCertVerificationError` means validation failed locally. Code in this lab is `NOT_TESTED`; treat the described output as illustrative.

## Expected Output

No captured output is fabricated here. Your host determines the values. Expect these shapes.

- The subject line contains the organisation or domain value.
- The issuer line names a certificate authority.
- The dates show a not-before and a not-after time.
- The serial number is a hexadecimal value.
- The subject alternative name list contains one or more names, possibly a wildcard.
- The verification section of `openssl s_client` reports success or an error code.
- The log search returns an array with entries that contain names and times.

A self-signed lab certificate will produce a verification error. That is expected. Record the error text exactly.

## Interpretation

Start with the served certificate. Does the subject alternative name list cover the name you queried? Does the current time fall between the two dates? Does the chain contain a leaf and at least one intermediate? Record each answer separately.

Then read the log result. A log entry proves that a certificate was recorded at a stated time. It does not prove the certificate was deployed. Compare serial numbers. A match shows that the served certificate is the logged one. A difference is an observation, not a failure. A renewal may have produced a new certificate after the log query.

Classify your notes. The subject, issuer, dates, and serial are observed facts from a named method. The conclusion that the served and logged certificates are the same is a corroborated finding if serial numbers match. The statement that the host is trustworthy is an assessment that this lab cannot support.

### Worked example of a mismatch

Suppose the served certificate has one serial number and the most recent log entry has another. The note records both with their times. The assessment says the served certificate was not the newest logged certificate at the time of the query. The limitation says the log search may be incomplete and a newer entry may exist in another log. The note does not claim misissuance.

### Worked example of a name mismatch

Suppose the subject alternative name list contains a wildcard and your queried name is two labels below it. A wildcard covers one label. The note records that the name is not covered. The assessment says the host presented a certificate that does not match the queried name. The limitation says SNI may have been wrong or the host may serve several sites. Check the server name setting before reporting a problem.

### Evidence table template

| Item | Method | Value | Time | Source label |
|---|---|---|---|---|
| Leaf subject | Direct TLS | Observed | Recorded | Own host |
| Leaf issuer | Direct TLS | Observed | Recorded | Own host |
| Not before and not after | Direct TLS | Observed | Recorded | Own host |
| Serial number | Direct TLS | Observed | Recorded | Own host |
| Subject alternative names | Direct TLS | Observed | Recorded | Own host |
| Logged serial number | Public log | Observed | Recorded | Named service |
| Logged names | Public log | Observed | Recorded | Named service |

Use one row per field. Add a column for agreement when both methods returned the same kind of value. Keep the raw response files referenced by file name. A reviewer should be able to repeat the comparison.

### Chain reading

The chain section of `chain.txt` contains several certificate blocks. The first block is the leaf. The following blocks are intermediates. A root is usually not sent by the server. Your client supplies it from its trust store. Count the blocks and record the issuer of each. An intermediate whose issuer matches the next block is part of a consistent chain. A missing intermediate may produce a verification error even though the leaf is correct.

### Reporting habit

Write the finding in three short sentences. First, state what the server presented. Second, state what the log recorded. Third, state whether they matched by serial number. Add one limitation sentence about coverage or timing. This structure prevents a reader from confusing the two sources.

## Limitations

- A direct TLS connection reveals the researcher's address in server logs.
- A local trust store may differ from a browser's trust store.
- A missing intermediate can cause a local error that another client does not see.
- A log search service has incomplete coverage.
- A wildcard covers one label level only.
- A certificate proves a name claim, not service integrity.
- One observation at one time says nothing about other times.

## Cleanup

1. Keep `evidence.md`, `chain.txt`, and the log response for study.
2. Unset the environment variables with `unset LAB_HOST LAB_PORT`.
3. Remove any temporary files that contain a private key. Never share a private key.
4. Delete the virtual environment if you created one and no longer need it.
5. Check saved files for accidental credentials or personal data.

## Review Questions

1. Why must you set the server name when fetching a certificate?
2. Which certificate field is authoritative for covered names in modern clients?
3. What does a signed certificate timestamp tell you?
4. Why can a logged certificate differ from a served certificate?
5. What is the difference between a validation error and a name mismatch?
6. Which parts of this lab are passive and which are direct?
7. Why is a certificate not proof that a service is secure?

## References

- [RFC 5280 — Internet X.509 public key infrastructure certificate profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-27.
- [RFC 8446 — The Transport Layer Security protocol version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-27.
- [RFC 6962 — Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF, 2013. Accessed 2026-11-27.
- [OpenSSL command documentation](https://docs.openssl.org/master/man1/openssl/) — OpenSSL project. Accessed 2026-11-27.
- [crt.sh certificate search](https://crt.sh/) — Sectigo. Accessed 2026-11-27.
- [Python ssl module documentation](https://docs.python.org/3/library/ssl.html) — Python Software Foundation. Accessed 2026-11-27.
