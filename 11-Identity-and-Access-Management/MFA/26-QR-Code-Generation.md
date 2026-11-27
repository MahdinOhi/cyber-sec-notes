---
title: QR Code Generation for MFA Enrollment
module: Identity and Access Management
category: Implementation
difficulty: Intermediate
tags:
  - mfa
  - qr-code
  - otpauth
  - enrollment
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# QR Code Generation for MFA Enrollment

> [!info]+ Key idea
>
> A QR code is a machine-readable picture of an `otpauth://` URI that contains the shared secret. It is a convenient provisioning channel, not a security control. Treat the image, the URI, and the Base32 string as secrets.

## Introduction

Authenticator applications can scan a quick response code, shortened to QR code, to import a credential. The image encodes a URI that carries the secret, issuer, account label, and algorithm parameters. This removes manual typing and reduces errors.

The QR code itself provides no confidentiality. Anyone who can photograph or screenshot the image has the key. The security of the enrollment flow comes from the authenticated protected channel, the one-time display, and the proof-of-possession step. [[25-TOTP-Enrollment-Flow]] covers the flow; this note covers the image generation and safe delivery.

QR codes are standardised in ISO/IEC 18004. The Python `qrcode` package is a maintained implementation. Use it rather than writing an encoder.

> [!warning]+ Do not log the provisioning URI or image
>
> A QR image in a log, cache, analytics event, or support ticket is equivalent to publishing the OTP key. Generate it on demand and discard it after display.

## The otpauth URI

The Key URI Format used by Google Authenticator and compatible applications has the following form for TOTP:

`otpauth://totp/Issuer:label?secret=BASE32&issuer=Issuer&algorithm=SHA1&digits=6&period=30`

For HOTP, the scheme is `otpauth://hotp/` and the `counter` parameter replaces `period`.

Fields have the following meaning.

- The scheme selects TOTP or HOTP.
- The path contains the issuer and the account label, separated by a colon. Both should be percent encoded when they contain reserved characters.
- `secret` is the Base32-encoded key, usually without padding.
- `issuer` groups credentials in the application UI.
- `algorithm` names the hash, normally SHA1, SHA256, or SHA512.
- `digits` is the code length, normally six.
- `period` is the time step in seconds for TOTP, normally 30.
- `counter` is the initial counter for HOTP.

Use the reserved `.test` domain for labels in a lab. Never use real email addresses in examples.

## Generating a QR Code in Python

`pyotp` builds the URI and `qrcode` renders the image. The following illustrative example is `NOT_TESTED`.

```python
import io
import pyotp
import qrcode
from qrcode.constants import ERROR_CORRECT_M

USER_ID = "ada.lovelace@example.test"
secret = pyotp.random_base32(length=32)
uri = pyotp.TOTP(secret).provisioning_uri(name=USER_ID, issuer_name="Lab IAM")

qr = qrcode.QRCode(
    version=None,
    error_correction=ERROR_CORRECT_M,
    box_size=8,
    border=4,
)
qr.add_data(uri)
qr.make(fit=True)
image = qr.make_image(fill_color="black", back_color="white")

buffer = io.BytesIO()
image.save(buffer, format="PNG")
png_bytes = buffer.getvalue()
```

Purpose: produce a PNG image that an authenticator application can scan.

Prerequisites: Python 3.11 or newer. Dependencies: `pyotp`, `qrcode`, and Pillow, which `qrcode` uses for image output.

Installation:

```bash
python3 -m pip install pyotp qrcode Pillow
```

Explanation: `ERROR_CORRECT_M` gives moderate error correction, which balances density and robustness. `box_size=8` gives a readable image at typical screen sizes. `border=4` provides the quiet zone that scanners expect. `fit=True` selects the smallest version that fits the data. Expected output format is PNG bytes in memory.

Error handling: catch failures from the image library and return a generic error. Do not include the URI in the error. Security considerations: generate the image on demand, serve it over HTTPS, and do not persist it. Limitations: this snippet does not show HTTP delivery or access control.

## Serving the Image in Flask

Return the PNG directly in an HTTP response with headers that discourage caching.

```python
from flask import Response, session, abort
import io
import pyotp
import qrcode

@app.get("/mfa/qr")
def mfa_qr():
    blob = session.get("pending_encrypted_key")
    if not blob:
        abort(404)
    secret = decrypt_key(blob)
    uri = pyotp.TOTP(secret).provisioning_uri(
        name=current_user.id, issuer_name="Lab IAM"
    )
    qr = qrcode.make(uri)
    out = io.BytesIO()
    qr.save(out, format="PNG")
    return Response(
        out.getvalue(),
        mimetype="image/png",
        headers={
            "Cache-Control": "no-store, no-cache, must-revalidate",
            "Pragma": "no-cache",
        },
    )
```

Explanation: the endpoint derives the URI from an encrypted pending key in server-side session state. `Cache-Control: no-store` prevents browsers and proxies from retaining the image. Expected output is a PNG response.

Error handling: return 404 when no enrollment is pending. Security considerations: require an authenticated session at the binding AAL, serve only over HTTPS, and do not log the response body. Limitations: the example omits rate limiting and a content security policy.

## Serving the Image in Django

Django can return the same bytes with `HttpResponse`.

```python
from django.http import HttpResponse
from django_otp.plugins.otp_totp.models import TOTPDevice

def enrollment_qr(request):
    device = TOTPDevice.objects.filter(user=request.user, confirmed=False).first()
    if device is None:
        return HttpResponse(status=404)
    qr = qrcode.make(device.config_url)
    out = io.BytesIO()
    qr.save(out, format="PNG")
    response = HttpResponse(out.getvalue(), content_type="image/png")
    response["Cache-Control"] = "no-store"
    return response
```

Explanation: `device.config_url` supplies the URI. The response carries a no-store header. Expected output is PNG bytes. Error handling returns 404 when no pending device exists. Security considerations: enforce the binding AAL in the view and keep the key field encrypted at rest. Limitations: the snippet omits throttling and notification.

## Accessibility and User Guidance

Not every user can scan a code. Provide the Base32 string in grouped characters with a copy button. Show the issuer and account label in plain text so users can verify they are enrolling the right credential.

Tell users that the image is a secret and should not be saved or shared. Explain that they will prove possession with a code before the factor becomes active.

Use sufficient image size and contrast. A very dense QR code fails on small screens. Short labels reduce the data and the required module count.

## Security Analysis

Image leakage is the main risk. A screenshot in a chat message or a support ticket exposes the key. There is no way to revoke the exposure except re-enrollment.

Caching is a common leak path. Proxies and browsers may store images unless headers forbid it. Set no-store on the endpoint.

Page source exposure occurs when a template embeds the URI directly. Generate the image server-side and avoid putting the URI in HTML attributes or data variables.

Denial of service is possible if image generation is expensive and unauthenticated. Require a session and rate limit the endpoint.

Phishing resistance is not affected by the QR code. TOTP remains phishable because the user types the code. [[05-Phishing-Resistance]] explains the difference.

## Testing

A lab validation plan should assert the following. The generated image decodes to the expected URI. The URI contains the synthetic account label and issuer. The secret has 32 Base32 characters. The image response carries no-store headers. An unauthenticated request receives an error. The URI does not appear in application logs. After enrollment, the endpoint no longer serves the image.

Use a QR decoding library in the test, not a manual scan. Keep test secrets synthetic and discard them after the test.

## Common Mistakes

Embedding the secret in a static image or email is a serious mistake.

Logging the URI during debugging exposes the key.

Using a very high error correction level makes the code dense and hard to scan.

Omitting the issuer label confuses users with several credentials.

Serving the image from a cacheable URL leaves copies in browser storage.

## QR Code Standards and Rendering Details

A QR code is a two-dimensional barcode standardised in ISO/IEC 18004. It stores data in a grid of modules. Error correction lets a scanner recover data when part of the image is obscured. Four levels exist: L, M, Q, and H. Level M is a sensible default for provisioning URIs because it balances density and robustness.

The quiet zone is a plain border around the modules. Scanners need it to locate the code. Four modules is the conventional width. A design that crops the image tightly can make it unscannable even though the data is correct.

Version refers to the grid size. A larger payload needs a larger version. An `otpauth://` URI with a long label and several parameters can push the version up, making modules small on a phone screen. Keep labels short and omit parameters that use defaults.

Contrast matters. Black modules on a white background scan reliably. Light-on-dark themes may work but should be tested. Avoid overlaying logos on the centre unless the error correction level is high and the overlay is small.

### URI Encoding Rules

The URI follows the general syntax `scheme://authority/path?query`. The authority for TOTP is `totp` and for HOTP is `hotp`. The path carries the issuer and label separated by a colon. Reserved characters in either part must be percent encoded. A space becomes `%20`, a colon inside a label becomes `%3A`, and an ampersand becomes `%26`.

The query parameters are `secret`, `issuer`, `algorithm`, `digits`, and `period` or `counter`. Values should also be percent encoded. The `secret` is Base32 without padding in most implementations. A Base32 alphabet uses A to Z and digits 2 to 7. Lowercase letters are accepted by many applications but should be avoided.

The issuer parameter should match the leading part of the path. Applications use it to group credentials. A mismatch creates duplicate groups and confuses users who hold several credentials.

### Security Properties of the Image

The image is a bearer token. Anyone who captures it has the key. It differs from a password only in representation. Treat it with the same care.

Do not persist the image. Generate it in memory and return it directly. Set `Cache-Control: no-store` and `Pragma: no-cache`. Avoid placing the URI in HTML, JavaScript variables, data attributes, or analytics events. A browser developer tools session should not reveal the secret after the page has loaded.

Do not send the image by email or chat. Those systems store copies indefinitely. Tell users explicitly not to screenshot the image. A screenshot in a photo library is a durable copy of the credential.

The QR endpoint must require an authenticated session at the binding AAL. An unauthenticated endpoint that generates images for arbitrary accounts is a key extraction service. Rate limit it as well.

### Fallback and Accessibility

Manual entry is essential. Some users cannot scan, some cameras fail, and some authenticator applications do not support scanning on a given platform. Show the Base32 string in groups of four characters with a copy control. Make the groups selectable so users can type or paste them.

Provide clear text stating the issuer and account label. Users with several credentials need to know which one they are enrolling. Support screen readers by giving the image an alternative text description that does not include the secret.

Test the image on the smallest screen in scope. A dense code on a low-resolution display will fail. Reduce the label length or the error correction level if needed, but keep the quiet zone.

### Library Behaviour

The Python `qrcode` package accepts a data string and produces an image through Pillow. `qrcode.make` is a convenient shortcut. `QRCode` with explicit parameters gives more control. The `fit=True` option selects the smallest version that holds the data.

Pillow handles image encoding. Use PNG because it is lossless. JPEG compression can damage module edges and reduce scannability. Set the MIME type to `image/png` in the HTTP response.

Test decoding with a library rather than only by eye. A round-trip test asserts that the decoded string equals the generated URI. Run it for each supported parameter combination.

### Worked Scenarios with Synthetic Identities

Scenario one: `grace.hopper@example.test` scans a QR code while a colleague stands behind her. The colleague photographs the screen. The credential is compromised. The response is re-enrollment and user education, not a change to the QR format.

Scenario two: `alan.turing@example.test` uses a browser with a strict content security policy that blocks inline images. The application returns a data URL that the policy rejects. The fix is to serve the PNG from a dedicated endpoint with the no-store header.

Scenario three: A service caches QR images at a CDN. A shared cache retains them after the user leaves the page. Another user on the same shared machine sees the image. The fix is no-store headers and no CDN caching.

### Validation Checklist

A lab plan should assert the following. The decoded image equals the URI. The URI contains the correct issuer and label. The secret is 32 Base32 characters. The response uses PNG and no-store headers. An unauthenticated request fails. The URI does not appear in logs or page source. After enrollment the endpoint no longer serves an image. The manual key is available as a fallback.

## Implementation Variants and Detailed Code Analysis

The `qrcode` package offers two interfaces. `qrcode.make(data)` is a convenience function that selects defaults and returns an image. `QRCode(version, error_correction, box_size, border)` gives explicit control. For provisioning URIs, explicit control is preferred because the data length varies with the label and parameters. Use `fit=True` so the smallest suitable version is selected automatically.

Error correction levels have different costs. Level L recovers about seven percent of codewords, M about fifteen, Q about twenty-five, and H about thirty. Higher levels make the image denser but more robust to damage or overlay. Level M is a good default for a screen image. Level H is useful when a small logo must be placed in the centre, but the logo must remain small enough for the correction capacity.

The image size is `box_size` multiplied by the module count plus the border. A 30-module code with eight-pixel boxes and a four-module border is about 304 pixels square. That is readable on a phone screen. A long label can push the code to 40 modules, which is about 384 pixels. Keep labels short to avoid a dense image.

PNG is the correct output format. It is lossless, so module edges remain sharp. JPEG compression introduces artifacts that can break scanning. Set the MIME type to `image/png` and avoid re-encoding the image in a templating layer.

The Flask and Django examples both derive the URI from an encrypted pending key in server-side session state. That pattern avoids storing plaintext and ensures the image cannot be regenerated after enrollment completes. Both set a no-store response header. The Django example uses `HttpResponse` with `content_type="image/png"` and a `Cache-Control` header; the Flask example uses `Response` with a `mimetype` argument.

Error handling should be minimal and safe. If no enrollment is pending, return 404 rather than an error that reveals account state. If image generation fails, return a generic server error without including the URI. Do not write the exception message to a client response, because libraries sometimes include the input data in exceptions.

Testing should include a round trip. Generate the image, decode it with a QR library, and assert that the decoded string equals the URI. Then parse the URI and assert the scheme, issuer, label, secret length, algorithm, digits, and period. This catches encoding errors that a visual check would miss.

## Advanced URI Topics

The Key URI Format is a convention maintained in the Google Authenticator project documentation rather than an IETF standard. Most authenticator applications support it, but parameter handling varies. Some applications ignore `algorithm` and assume SHA-1. Some require `period` to be present. Test with the applications supported by the user population.

Percent encoding is the most common source of parsing errors. A label containing an email address includes an `@`, which is allowed in a URI path but may be handled inconsistently. A colon separates issuer and label, so a colon in the label should be encoded. An ampersand in the query must be encoded or it starts a new parameter. Use the standard library's URL quoting functions rather than manual substitution.

The secret parameter is Base32 without padding. A 160-bit key is 32 characters. Some libraries append `=` padding to reach a multiple of eight characters. Most applications accept either form, but consistency avoids decoding errors. Validate the decoded byte length rather than the string length.

Some applications support a `counter` parameter for HOTP and a `period` parameter for TOTP. Do not include both. A URI with contradictory parameters causes undefined behaviour. Store the method with the credential and generate the matching URI shape.

The `issuer` query parameter and the issuer part of the label should match. Applications use the issuer to group credentials and display a name. A mismatch creates two groups for the same service and confuses users who hold several accounts.

## Privacy and Operational Risks

A QR image is personal data when it encodes an account label. It is also a secret. Both properties argue for minimal retention and no caching. Do not place images in a content delivery network, even a private one. Do not include them in error reports or crash dumps.

A user who photographs the enrollment screen creates a copy that the application cannot revoke. User guidance should explicitly warn against this. If a secret is suspected to be exposed, revoke the credential and re-enroll. There is no safe way to know whether a screenshot was shared.

Accessibility requires a manual fallback. A user with a visual impairment may rely on a screen reader and cannot scan an image. Show the Base32 string in selectable groups and provide copy functionality. The image should have alternative text that describes the purpose without revealing the secret.

## Validation Checklist

A lab validation plan should assert the following. The decoded image equals the generated URI. The URI contains the correct issuer and label. The secret decodes to twenty bytes. The response uses PNG, no-store headers, and the correct MIME type. An unauthenticated request fails. The URI does not appear in logs, page source, or analytics events. After enrollment the endpoint no longer serves the image. The manual key is available and decodes to the same bytes. Two users receive different secrets. A long label still produces a scannable image at the tested screen size.

## Final Review Notes

A QR code is a convenience for transferring a secret, not a security mechanism. Its security depends on the channel used to display it and on the discipline applied afterwards. Generate it in memory, serve it over HTTPS with no-store headers, require an authenticated session at the binding AAL, and never log it.

The image encodes an `otpauth://` URI. Build the URI with a maintained library so encoding and parameters are correct. Store the same parameters with the credential so future verification agrees with what the user scanned. Test decoding and parsing rather than relying on a visual check.

Provide a manual fallback for accessibility and camera failures. Show the Base32 string in selectable groups. Explain to users that both forms carry the same secret and should be protected equally.

Common failures are a missing quiet zone, excessive density from a long label, a JPEG re-encode, and caching at a proxy. Each has a simple fix. Keep labels short, use PNG, set no-store, and test on the smallest supported screen.

The endpoint should stop serving the image once enrollment is confirmed. A still-available image is a second exposure window. Tie availability to the pending credential state described in [[31-MFA-Status-Management]].

## Review and Validation Summary

The QR image is a transient carrier of a long-lived secret. Treat it as a bearer token. Generate on demand, serve over HTTPS with no-store, require an authenticated session, avoid logs and caches, and stop serving after enrollment. Build the URI with a maintained library and store the same parameters with the credential.

Validate by decoding the image and parsing the URI. Check the secret length, issuer, label, algorithm, digits, and period. Test on the smallest supported screen. Provide a manual fallback and explain to users that both forms carry the same secret.

## Additional Implementation Notes

Test the scanner on a locked phone. Some applications require device unlock before showing an enrolled credential, but scanning a new one usually happens from the camera. Verify that the flow works on the operating system versions in scope.

Check the image after a screenshot and re-encode. If users screenshot despite guidance, the image should remain scannable, but the secret is then exposed. Treat the exposure as a credential compromise and re-enroll.

Review the endpoint after enrollment. A pending credential state should control availability. Once the credential is active, the QR endpoint should return a not-found response. This closes a second exposure window.

## Last Review Point

The image is the secret. Generate it on demand, serve it with no-store headers, require an authenticated session, decode it in tests, and stop serving after enrollment. Provide a manual fallback. A screenshot is a credential copy that cannot be revoked except by re-enrollment.

## Summary

A QR code encodes an `otpauth://` URI containing the shared secret. Use `pyotp` to build the URI and `qrcode` to render the image. Serve it on demand over HTTPS with no-store headers, require an authenticated high-assurance session, and never log the URI or image. Always provide a manual Base32 fallback. Continue with [[27-TOTP-Verification]] and [[TOTP-Enrollment-Lab]].

## References

- [Key URI Format for Google Authenticator](https://github.com/google/google-authenticator/wiki/Key-Uri-Format) — Google. Accessed 2026-11-27.
- [ISO/IEC 18004:2015, QR code bar code symbology specification](https://www.iso.org/standard/62021.html) — ISO/IEC. Accessed 2026-11-27.
- [qrcode library documentation](https://pypi.org/project/qrcode/) — qrcode contributors. Accessed 2026-11-27.
- [pyotp documentation](https://pyauth.github.io/pyotp/) — PyOTP contributors. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
