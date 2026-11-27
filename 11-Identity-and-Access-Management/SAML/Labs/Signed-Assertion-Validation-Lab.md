---
title: Signed Assertion Validation Lab
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - lab
  - signature
  - replay
  - wrapping
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Signed Assertion Validation Lab

> [!info]+ Key idea
>
> This lab verifies a genuine SAML signature, then deliberately breaks one property at a time and confirms that the service provider rejects the message. Each negative test maps to a required validation check.

## Lab Title

Validating Signed SAML Assertions and Testing Negative Cases in a Local Federation

## Objective

Verify a captured lab assertion independently with `xmlsec1` and through the SP toolkit. Then run a set of negative tests: altered content, wrong certificate, weak algorithm, audience mismatch, destination mismatch, expired time window, wrong request ID, replay, wrapping structure, and an external entity payload. For each case, confirm the SP creates no session. By the end, the reader can connect each failure to the control that detected it.

## Difficulty

Advanced. The reader needs the local federation, the inspection lab, and familiarity with the validation sequence in [[37-SAML-Assertion-Validation-Steps]].

## Estimated Duration

120 to 150 minutes.

## Prerequisites

- Working local IdP and SP with strict mode enabled.
- A captured baseline response from [[Assertion-Inspection-Lab]].
- `xmlsec1`, `openssl`, and the Python lab environment.
- A replay cache such as local Redis or a simple shared dictionary for the lab.
- Synthetic identity `lab-user-01` only.

> [!warning]+ Authorized practice only
>
> Run every negative test against the local SP. Never send crafted SAML messages to a production system. Keep all identities synthetic and all keys lab-only.

## Environment

The lab uses three views of the same response: the original captured message, a modified copy, and the SP's validation result. The baseline must succeed before any negative test begins. If the baseline fails, repair the federation first.

```mermaid
flowchart TD
  A["Capture valid lab response"] --> B["Verify with xmlsec1"]
  A --> C["Process with SP toolkit"]
  C --> D{"Baseline accepted?"}
  D -->|No| E["Fix configuration first"]
  D -->|Yes| F["Create one modified copy per test"]
  F --> G["Post to ACS"]
  G --> H{"Session created?"}
  H -->|Yes| I["FAIL: investigate control"]
  H -->|No| J["PASS: record detecting check"]
```

The diagram makes the rule explicit: a negative test passes only when no session is created. A rejection with a confusing error is still a pass, as long as the security boundary holds.

## Required Tools

- `xmlsec1` for independent signature verification.
- `openssl` for certificate fingerprints.
- Python with `python3-saml`, `lxml`, and `defusedxml`.
- Browser developer tools for the initial capture.
- A text editor for the test report.
- Optional: Redis for the replay cache.

## Setup Instructions

Activate the virtual environment and confirm `strict` is true in the SP settings. Confirm `wantMessagesSigned`, `wantAssertionsSigned`, `wantNameId`, and `rejectDeprecatedAlgorithm` are set as in [[40-SP-Configuration]].

Create a separate report table with columns for test name, modified field, expected detecting check, observed result, and session created. Do not store full modified messages in the report.

Verify the baseline signature outside the application.

```bash
xmlsec1 --verify \
  --pubkey-cert-pem saml-lab/idp/certs/idp-signing.crt \
  --id-attr:ID Assertion \
  saml-lab/captures/baseline-response.xml
```

Purpose: isolate signature verification from SP code. Prerequisites: `xmlsec1` installed and a decoded baseline response saved as XML. Explanation: `--pubkey-cert-pem` supplies the trusted certificate. `--id-attr:ID Assertion` tells the tool how to resolve the reference URI. Expected output format: a status line reporting a successful verification. Error handling: a reference resolution error means the ID attribute name or namespace is wrong. Security considerations: run only on lab captures. Limitations: syntax varies by xmlsec1 version; illustrative and `NOT_TESTED` here. Testing: confirm the baseline reports success before running negative tests.

## Test Identities

Use `lab-user-01`. The baseline session should show this subject and the `lab-users` group. No test may create a session for `lab-admin-99`, because the IdP never signed an assertion for that identity. If a test does create such a session, the SP has a critical validation failure and the lab must stop until it is understood.

## Step-by-Step Procedure

1. Capture a valid response and complete a successful login. Record the baseline result.
2. Copy the decoded XML and create one modified copy per negative test. Change only one property in each copy.
3. Base64-encode each copy and post it to the SP ACS endpoint through a local form or a script.
4. Observe the SP error and check whether a session was created.
5. Record the result in the report.
6. Run the tests in the order in the table below, so each control is isolated.
7. After the replay test, confirm the consumed-ID cache contains the baseline assertion ID.
8. Restore the federation to its baseline state at the end.

## Commands and Code

Process a response through the toolkit and record failures without leaking detail.

```python
from onelogin.saml2.auth import OneLogin_Saml2_Auth


def process_and_report(req, session, cache, correlation_id):
    auth = OneLogin_Saml2_Auth(req)
    auth.process_response()
    errors = auth.get_errors()
    if errors:
        app.logger.warning(
            "reject codes=%s reason=%s cid=%s",
            errors, auth.get_last_error_reason(), correlation_id,
        )
        return None
    if not auth.is_authenticated():
        return None

    received = auth.get_last_response_in_response_to()
    pending = session.get("saml_pending_requests", {})
    if not received or pending.pop(received, None) is None:
        return None

    ids = [str(auth.get_last_assertion_id()),
           str(auth.get_last_message_id())]
    pipe = cache.pipeline()
    for value in ids:
        pipe.set("saml:seen:" + value, "1", ex=600, nx=True)
    if not all(pipe.execute()):
        return None

    session.modified = True
    return auth.get_attributes()
```

Purpose: apply the full validation funnel to each test message. Prerequisites: strict mode, a pending-request store, and a shared cache. Explanation: toolkit errors and authentication state are checked first. Correlation and replay follow. Expected output: subject attributes for the baseline, `None` for every negative test. Error handling: any exception must be treated as rejection. Security considerations: log codes privately and never show raw errors to the browser. Limitations: illustrative and `NOT_TESTED` in this environment. Testing: run the baseline and all negative cases.

Negative test matrix:

| Test | Change made | Expected detecting check |
|---|---|---|
| Altered subject | Change `NameID` text | Digest mismatch |
| Wrong certificate | Verify with SP certificate | Signature verification failure |
| Weak algorithm | Change `SignatureMethod` to rsa-sha1 | Deprecated algorithm rejection |
| Audience mismatch | Replace audience with another SP | Audience validation |
| Destination mismatch | Change ACS URL | Destination validation |
| Expired time | Set `NotOnOrAfter` in the past | Time condition validation |
| Request mismatch | Change `InResponseTo` | Pending-request correlation |
| Replay | Resubmit the baseline response | Consumed-ID cache |
| Wrapping | Move signed assertion into `ds:Object` | Structure or signature failure |
| External entity | Add a DTD with an external entity | Parser rejection |

For the wrapping test, keep the signed assertion intact but insert an attacker assertion with `lab-admin-99` at the top level. The SP must reject the message. A successful login as `lab-admin-99` means the SP is consuming an unverified node; stop and review [[27-XML-Signature-Wrapping]].

For the external entity test, use a harmless synthetic lab path and confirm the parser refuses to read it. See [[35-XXE]]. Do not point the entity at a real file or network address.

## Expected Results

- The baseline response verifies with `xmlsec1` and is accepted by the SP.
- Every modified response is rejected.
- No negative test creates a session.
- The replay test fails only on the second presentation of the baseline.
- The wrapping test fails even though the signature over the hidden assertion remains valid.
- The external entity test produces a parse rejection and no file access.
- The test report lists the detecting check for each case.

## Technical Explanation

Signature verification proves that a specific node set was signed. It does not prove that the values the application reads came from that node set. The wrapping test demonstrates the gap: the signature is valid, but the application must still reject because the structure is ambiguous. A toolkit in strict mode rejects unexpected structure; an application that re-finds the assertion after verification may not.

The altered-subject test shows a different property. Changing a character inside the assertion changes the digest. The signature no longer matches, so the toolkit rejects before any identity decision is made. This is the normal case people imagine when they hear "invalid signature."

The replay test is unique because the message is unchanged. Signature, audience, destination, and time all pass. Only the consumed-ID cache detects the second use. This is why a signature log alone cannot detect replay.

The external entity test happens before cryptography. A hardened parser refuses the payload during parsing. A permissive parser would have performed the file read before the signature check could reject the document. This ordering is why parser hardening belongs in the validation sequence.


### Additional background on negative testing

A security control is only as good as the test that proves it works. Positive tests show that a system functions; negative tests show that it refuses what it should. This lab deliberately breaks one property at a time so the detecting control is unambiguous. If two properties are changed at once, the first failure may hide the second, and the result teaches less.

Order matters for the same reason. Run the baseline first, then the digest test, then the key test, then the policy and condition tests, then replay, then wrapping and parser attacks. This order moves from the inner cryptographic checks to the outer structural ones. A failure in an early test is a reason to repair the environment before continuing; later tests assume the earlier controls work.

Record the outcome as a pair: the check that should have detected the change and the check that actually did. A mismatch is interesting. For example, a wrapping attempt might be rejected by structural validation rather than by the signature check, which is a valid and desirable outcome. What matters is rejection with no session.

### Extra exercise: algorithm downgrade with a valid signature

Reconfigure the lab IdP to sign with SHA-1 and produce a genuinely valid weak response. Confirm the SP rejects it while `rejectDeprecatedAlgorithm` is enabled. Temporarily disable the flag in the lab and confirm the message is accepted, then restore it. This shows that the control is doing real work rather than merely being present in the configuration. Repeat with a SHA-1 digest method to confirm the digest allowlist is also enforced.

### Extra exercise: cache poisoning resistance

Send a message with an invalid signature but a plausible assertion ID, then immediately send a valid message with the same ID. Confirm the valid message still succeeds. A correct implementation inserts identifiers only after validation, so an invalid message cannot suppress a legitimate login. If the valid message fails, the replay check is placed too early and has become a denial-of-service path.

Finish the lab by restoring the baseline settings and confirming one clean login. Delete all captured and modified messages, clear the cache, and record only outcomes. A lab that ends in a working state is a lab that can be repeated.

### More on interpreting results

A rejection is a pass only when no session was created. Check the session store after each case, not just the error page. An application can display a generic error while still writing session data, and that is a defect. Similarly, an error does not tell you which control fired. Read the log reason and the test design to identify the detecting check. When they disagree, record the discrepancy; it may reveal that a check is being skipped in favour of an earlier one.

Some tests can be stopped by more than one control. A wrapping attempt may be rejected by structural validation before the signature code runs. That is acceptable and often preferable, because structural rejection avoids expensive cryptographic work on hostile input. The requirement is rejection, not a particular error string.

### Preparing the report

Write the report with one row per test: name, single change made, expected detecting control, observed error family, and session created. Add a short conclusion stating whether every negative case was rejected. Do not include the modified XML or the base64 field. Include the library versions and the strict-mode setting so a reader knows the conditions of the test.

After the report is written, restore the baseline and confirm one clean login. This final positive test proves that the SP was not left in a weakened state by the experiments. Delete all captures and clear the cache. The lab is finished when the environment is clean and the report is safe to share.
## Verification

- Confirm the baseline session contains `lab-user-01` and no other identity.
- Confirm each negative test produced a log entry with a reason.
- Confirm no browser cookie or server session exists after a rejected test.
- Confirm the consumed-ID cache holds the baseline assertion ID after the first successful login.
- Confirm the IdP logs show which messages it signed, and that no `lab-admin-99` assertion was ever issued.
- Confirm the SP settings still show `strict: true` after all tests.
- Re-run the baseline at the end and confirm it still succeeds.

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| Baseline fails | Metadata or clock misconfiguration | Repair before negative tests |
| xmlsec1 cannot resolve reference | Wrong `--id-attr` value | Check ID attribute and namespace |
| Altered subject accepted | Digest check bypassed | Enable strict mode and assertion signature |
| Wrapping accepted | Application re-finds assertion | Use toolkit accessors only |
| Replay accepted | Cache missing or not atomic | Add shared cache with `nx` insert |
| Weak algorithm accepted | Reject flag disabled | Enable `rejectDeprecatedAlgorithm` |
| External entity read | Permissive parser in use | Use hardened parser everywhere |
| Inconsistent results | Multiple SP instances with local caches | Use a shared store |

## Security Considerations

Every crafted message stays in the lab. Do not reuse a captured baseline response outside this environment, because it is a valid credential until it expires. Do not write private keys or full messages into the report. When testing wrapping, document the structure, not the payload. When testing XXE, use only synthetic paths. Stop the exercise immediately if any test creates a session for `lab-admin-99`, and treat it as a defect to fix, not a curiosity.

## Cleanup

Delete all captured and modified messages. Clear the replay cache. Stop the servers and remove pending session entries. If the lab is complete, remove the hostnames and the lab directory including private keys. If continuing study, keep the federation but reset settings to the verified baseline and confirm one clean login.

## Review Questions

1. Why does the wrapping test fail even with a valid signature?
2. Which control detects replay when every other check passes?
3. Why must parser hardening happen before signature verification?
4. What is the difference between a digest mismatch and a signature value mismatch?
5. Which test proves the SP consumes the verified node rather than the first assertion?
6. Why must a negative test confirm that no session was created, not just that an error appeared?

## References

- [OASIS SAML 2.0 Core](http://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](http://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [W3C XML Signature Best Practices](https://www.w3.org/TR/xmldsig-bestpractices/) — W3C. 11 April 2013. Accessed 2026-11-27.
- [Somorovsky et al., On Breaking SAML: Be Whoever You Want to Be](https://www.usenix.org/conference/usenixsecurity12/technical-sessions/presentation/somorovsky) — USENIX Security Symposium. 2012. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [xmlsec library](https://www.aleksey.com/xmlsec/) — Aleksey Sanin. Accessed 2026-11-27.
- [OWASP XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
