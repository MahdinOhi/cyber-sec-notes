---
title: SAML Assertion Inspection Lab
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - lab
  - inspection
  - base64
  - defusedxml
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SAML Assertion Inspection Lab

> [!info]+ Key idea
>
> This lab captures real messages from the local federation, decodes them safely, and reads the fields that drive validation. The goal is to connect every checkbox in the validation sequence to a visible value in the XML.

## Lab Title

Capturing and Reading SAML AuthnRequests, Responses, and Assertions in a Local Federation

## Objective

Capture a POST-binding response and a Redirect-binding request from the local federation. Decode them with a hardened parser, extract the identity and security fields, compare them with the SP configuration, and document the findings. By the end, the reader can explain where each validation check gets its value.

## Difficulty

Intermediate. The reader needs the local federation from [[SAML-IdP-SP-Setup-Lab]] and basic browser developer tools skills.

## Estimated Duration

60 to 90 minutes.

## Prerequisites

- A working local IdP and SP with exchanged metadata.
- Python environment with `lxml`, `defusedxml`, `isodate`, and `python3-saml`.
- Browser developer tools.
- A text editor for the observation report.
- Synthetic identity `lab-user-01` only.

> [!warning]+ Inspect only lab messages
>
> Never paste a real SAML assertion into a website or a shared document. A signed assertion is a replay asset and may contain personal data. See [[42-Assertion-Inspection]].

## Environment

The browser carries two message types. The AuthnRequest travels from the SP to the IdP in the HTTP Redirect binding. The Response travels from the IdP to the SP in the HTTP POST binding. The lab captures both in the Network tab of developer tools.

```mermaid
flowchart TD
  A["Browser: visit SP login"] --> B["Capture Redirect AuthnRequest"]
  B --> C["IdP login form"]
  C --> D["Capture POST SAMLResponse"]
  D --> E["Decode with safe parser"]
  E --> F["Extract fields"]
  F --> G["Compare with configuration"]
  G --> H["Observation report"]
```

The diagram shows that capture precedes decoding, and comparison precedes reporting. A field has no meaning until it is compared with what the SP expected.

## Required Tools

- Browser developer tools with log preservation enabled.
- Python 3 with `lxml` and `defusedxml`.
- The `xmlsec1` command line tool for optional signature verification.
- `openssl` for certificate fingerprint checks.
- A local text editor for the report.

## Setup Instructions

Activate the virtual environment and confirm the local federation works with one login. In the browser, open developer tools, select the Network tab, and enable preservation of logs across navigations. Clear existing entries. Confirm both hostnames resolve to loopback as in [[SAML-IdP-SP-Setup-Lab]].

Create a working directory for captures that is inside the lab and will be deleted during cleanup.

```bash
mkdir -p saml-lab/captures
chmod 700 saml-lab/captures
```

Purpose: create a private location for captured messages. Explanation: restrictive permissions reduce accidental sharing. Expected output: an empty directory. Error handling: on Windows, use folder properties to restrict access. Security considerations: do not place this directory in a synchronised cloud folder.

## Test Identities

Use `lab-user-01` with `cn=Lab User One` and `groups=lab-users`. Record the username and the time of login in the report. Do not record a password. Do not use `lab-admin-99` for the baseline capture, because the goal is to inspect an ordinary assertion first.

## Step-by-Step Procedure

1. Visit the SP login route and watch the Network tab. Identify the redirect to the IdP SSO endpoint and copy the full URL, including the query string.
2. Identify the `SAMLRequest` parameter. Record its length and note that it is base64 encoded after DEFLATE compression.
3. Authenticate as `lab-user-01` and identify the POST request to the SP ACS endpoint.
4. Copy the `SAMLResponse` form field and the `RelayState` value. Record the exact time.
5. Decode the AuthnRequest with the Redirect-binding helper and confirm its root element and ID.
6. Decode the SAMLResponse with the POST-binding helper and confirm its root element.
7. Extract the response-layer fields: `ID`, `InResponseTo`, `Destination`, `IssueInstant`, `Status`, and `Issuer`.
8. Extract the assertion-layer fields: `ID`, `Issuer`, `NameID`, `SubjectConfirmationData`, `Conditions`, `AudienceRestriction`, `AuthnStatement`, and `AttributeStatement`.
9. Extract the signature-layer fields: signature location, `SignatureMethod`, `DigestMethod`, `Reference@URI`, and the transforms.
10. Compare each field with the SP settings and IdP configuration. Write down any mismatch.
11. Optionally verify the signature with `xmlsec1` and note the result.
12. Write the observation report with field names and values. Do not include the full base64 message.

## Commands and Code

Decode a POST-binding response safely.

```python
import base64
from lxml import etree

SAFE = etree.XMLParser(resolve_entities=False, no_network=True,
                       load_dtd=False, huge_tree=False)


def decode_post(encoded):
    raw = base64.b64decode(encoded, validate=True)
    if len(raw) > 1_000_000:
        raise ValueError("too large")
    return etree.fromstring(raw, parser=SAFE)
```

Purpose: decode a `SAMLResponse` field without enabling hostile XML features. Prerequisites: `lxml`. Explanation: `validate=True` rejects stray characters. The parser disables DTDs, entity resolution, and network access. Expected output: an element tree. Error handling: reject decode and parse errors. Limitations: illustrative and `NOT_TESTED` here.

Decode a Redirect-binding request safely.

```python
import base64
import urllib.parse
import zlib


def decode_redirect(encoded):
    text = urllib.parse.unquote(encoded)
    raw = base64.b64decode(text, validate=True)
    inflater = zlib.decompressobj(-zlib.MAX_WBITS)
    out = inflater.decompress(raw, 1_000_001)
    if len(out) > 1_000_000 or not inflater.eof:
        raise ValueError("oversized or incomplete")
    return etree.fromstring(out, parser=SAFE)
```

Purpose: decode and inflate a compressed query-string message with a size bound. Prerequisites: the safe parser above. Explanation: raw DEFLATE is selected by the negative window bits. The bounded decompress call prevents a decompression bomb. Expected output: an element tree rooted at `AuthnRequest`. Error handling: reject incomplete streams. Limitations: illustrative and `NOT_TESTED` here.

Extract the key fields with namespace-aware lookups.

```python
NS = {
    "samlp": "urn:oasis:names:tc:SAML:2.0:protocol",
    "saml": "urn:oasis:names:tc:SAML:2.0:assertion",
    "ds": "http://www.w3.org/2000/09/xmldsig#",
}


def summarize(root):
    out = {
        "response_id": root.get("ID"),
        "in_response_to": root.get("InResponseTo"),
        "destination": root.get("Destination"),
        "status": root.findtext("samlp:Status/samlp:StatusCode",
                                namespaces=NS),
        "issuer": root.findtext("saml:Issuer", namespaces=NS),
    }
    assertion = root.find("saml:Assertion", NS)
    if assertion is not None:
        out["assertion_id"] = assertion.get("ID")
        out["name_id"] = assertion.findtext("saml:Subject/saml:NameID",
                                            namespaces=NS)
        out["recipients"] = [
            n.get("Recipient") for n in assertion.findall(
                "saml:Subject/saml:SubjectConfirmation/"
                "saml:SubjectConfirmationData", NS)
        ]
        out["audiences"] = [
            n.text for n in assertion.findall(
                "saml:Conditions/saml:AudienceRestriction/saml:Audience", NS)
        ]
        out["algorithms"] = [
            n.get("Algorithm") for n in
            assertion.findall(".//ds:SignatureMethod", NS)
        ]
    return out
```

Purpose: collect the fields used by validation into a small dictionary. Prerequisites: a safely parsed response. Explanation: lookups use namespace URIs, so prefix changes do not break the script. Expected output: a dictionary of field names to values. Error handling: missing fields are reported as `None` or empty lists. Security considerations: print only fields, never full personal content. Limitations: illustrative and `NOT_TESTED` here. Testing: run it on the captured lab response and compare with settings.

## Expected Results

- The AuthnRequest root element is `AuthnRequest` and has a random `ID`.
- The SAMLResponse root element is `Response` with `Version="2.0"`.
- `StatusCode` is Success.
- `InResponseTo` matches the AuthnRequest ID.
- `Destination` equals the SP ACS URL exactly.
- `Issuer` equals the IdP entity ID.
- The assertion audience equals the SP entity ID.
- `Recipient` equals the ACS URL.
- `NotBefore` and `NotOnOrAfter` surround the capture time.
- `NameID` is `lab-user-01`.
- Attributes are `cn` and `groups` only.
- `SignatureMethod` and `DigestMethod` are SHA-256 family identifiers.
- The reference URI is a same-document reference to the assertion ID.

## Technical Explanation

The browser is only a courier. The SP creates a request with a fresh ID and stores it. The IdP creates an assertion that names the subject, the audience, the recipient, and the time window, then signs it. The SP verifies the signature and compares the fields against its configuration. Every field in the report corresponds to one of those decisions.

The `InResponseTo` value proves that the response answers a request this browser session started. The audience restriction proves that the assertion was meant for this SP. The destination and recipient values prove that it was delivered to the intended endpoint. The time fields limit its life. The signature proves that the IdP issued the statement. None of these checks replaces the others.

The reference URI in the signature identifies the exact element that was signed. A value pointing into a `<ds:Object>` instead of the assertion would be a wrapping indicator. Reading this field is the only way a human can see which node the signature covers. For the mechanism, see [[27-XML-Signature-Wrapping]].


### Additional background on namespaces and encoding

SAML uses several XML namespaces at once. The protocol elements use the `samlp` namespace, assertions use `saml`, and signatures use `ds`. A prefix such as `saml:` is only a local alias for a namespace URI. A document may use different prefixes and still be correct. Inspection code must look up elements by namespace URI, which is why the helper in this lab uses a namespace map. Code that searches for the literal string `saml:Assertion` will fail on a valid document that uses another prefix.

Base64 encoding is not encryption. Anyone who captures the form field can decode it. The signature protects integrity, not confidentiality, which is why an encrypted assertion option exists. When inspecting an unencrypted response, remember that the content may be visible to browser extensions, proxy logs, and history. Handle lab captures as sensitive data even though the identities are synthetic.

The Redirect binding adds URL encoding and DEFLATE compression on top of base64. Copy the raw query parameter before the browser or a tool decodes it. If the signature is validated from the query string, any change to the encoding representation produces a different signed string. This is a frequent source of failures with IdPs that use lowercase hexadecimal encoding.

### Extra exercise: compare two logins

Capture responses for `lab-user-01` and `lab-admin-99` in the same session. Build a table with one column per field and one row per login. Identify which fields are identical and which differ. Expect the issuer, audience, recipient, time window, and signature algorithm to match, with the subject and attributes changing. If a security field changes between users, investigate the IdP configuration before continuing.

Now start two logins in two tabs and capture both AuthnRequests and both responses. Confirm each response carries the InResponseTo of its own request. This demonstrates why the SP pending store must be a collection. Restore a single-tab baseline afterward.

### More on comparison

The most useful output of this lab is not the decoded XML but the comparison table. A field in isolation tells you little. Placed beside the expected value, it either confirms the configuration or points to the defect. Build the table with three columns: field name, observed value, and expected value from configuration. Add a fourth column for the conclusion. This structure forces you to state what you expected before deciding whether the observed value is acceptable.

Practice the comparison with deliberately wrong expectations. Pretend the SP entity ID has a trailing slash and check what a mismatch would look like. Pretend the assertion lifetime is ten minutes and see how the observed timestamps compare. This trains the eye to notice small differences that are invisible during a rushed incident.

### Final note on privacy

Even synthetic labs teach good handling habits. Treat the capture directory as if it held real data: restrict permissions, keep it out of version control, and delete it at the end. The habit matters because the same workflow will later be used in a real environment where the assertion does contain personal data. A toolchain that is safe by default prevents the moment when a real message is pasted into a public decoder.

### Final reminder

Captured messages are evidence, not documentation. Keep them inside the lab, read only the fields you need, and delete them at cleanup. The comparison table you write from them is the durable result. A clear table lets you revisit a decision months later and understand exactly which values led to it.

### Final checklist expansion

Before closing the lab, verify that you can answer these questions from your own notes without opening the original message. Which entity issued the assertion? Which service was it for? Which request did it answer? When did it expire? What signature algorithm protected it? Which attributes were released? If any answer is missing, repeat that part of the inspection. The goal is not to collect XML but to understand the values that drive validation.

Delete the captured messages after the report is complete. Keep only the table of fields and conclusions. This mirrors good practice in a real environment, where the assertion itself is a credential and the observations are the evidence you are allowed to retain.
## Verification

- Confirm the AuthnRequest ID appears as `InResponseTo` in the response.
- Confirm the response ID and assertion ID are different.
- Confirm the audience contains the SP entity ID exactly.
- Confirm the certificate fingerprint in `KeyInfo` matches the trusted IdP certificate.
- Confirm the time windows are short and consistent with the IdP configuration.
- Confirm no DTD or entity declaration exists in either document.
- Confirm the SP created a session only after all checks passed.
- Repeat the capture with `lab-admin-99` and confirm only the subject and attributes change.

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| Response field not visible | Network log not preserved | Enable preservation and retry |
| Base64 decode error | Whitespace copied with value | Trim the field |
| Inflate error on request | Value copied after URL decoding twice | Copy raw query parameter |
| Parse error | Message truncated | Copy the full field |
| Namespace lookups return empty | Wrong namespace URI | Compare with the specification |
| Signature method shows SHA-1 | IdP misconfigured | Reconfigure IdP; see [[36-Weak-Algorithms]] |
| Audience differs from SP | IdP relying-party setting wrong | Recheck [[41-IdP-Configuration]] |

## Security Considerations

Keep captures inside the lab and delete them during cleanup. Do not display a capture in a shared screen or paste it into chat. Do not use online SAML decoders. When demonstrating a tampered message, change only a copy and keep the original for comparison. Never tamper with a production message.

The script prints only selected fields. Extending it to print the whole document would expose attribute data and a replay asset. Keep the inspection habit minimal: read what you need to answer a question.

## Cleanup

Stop the servers if the lab is finished. Delete the `captures` directory and any browser download of the messages. Remove temporary scripts that hold encoded values. If continuing to the validation lab, keep the federation and synthetic identities but delete all captured messages. Keep only the observation report with field names and non-sensitive values.

## Review Questions

1. Which field proves that the response belongs to your login attempt?
2. Where does the SP get the expected audience value?
3. Why do the response ID and assertion ID differ?
4. What does the reference URI tell you about what was signed?
5. Why must decoding use a hardened parser?
6. Which observed field would you check first if login failed with an audience error?

## References

- [OASIS SAML 2.0 Core](http://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](http://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OWASP XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [lxml documentation](https://lxml.de/) — lxml project. Accessed 2026-11-27.
- [defusedxml documentation](https://defusedxml.readthedocs.io/) — defusedxml project. Accessed 2026-11-27.
- [xmlsec library](https://www.aleksey.com/xmlsec/) — Aleksey Sanin. Accessed 2026-11-27.
