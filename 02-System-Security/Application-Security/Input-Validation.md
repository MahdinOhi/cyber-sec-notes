---
title: Input Validation
aliases:
  - Allowlisting
  - Trust Boundary Validation
tags:
  - system-security
  - application-security
  - validation
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Input Validation

> [!info]+ Key idea
>
> Input validation is the practice of checking data at the point where it enters a trusted area and accepting only values that match a known-good definition. The core rule is to allowlist (state what is permitted and reject everything else), validate server-side at every trust boundary, and canonicalise before checking so that encoded or unusual representations cannot slip through.

> [!warning]+ Authorized-lab scope
>
> All vulnerable code here is for study in a local virtual environment or container on an isolated network. Use dummy values only. Never test these patterns against a real service or real user data.

## What counts as input

Beginners often think input means the text a user types into a form. In security, input is any data that crosses a boundary into code that trusts it. That includes:

- HTTP request data: query parameters, form fields, JSON bodies, headers, cookies, and uploaded files.
- URL components such as path segments and identifiers.
- Data read from files, databases, message queues, and caches, especially if another user or system wrote it.
- Responses from third-party APIs.
- Environment variables and command-line arguments.
- Values from a browser, which is entirely under the attacker's control even if your JavaScript validates them.

The key insight is that validation belongs at the trust boundary, not at the place where the data is eventually used. A value from a request that will be stored in a database and displayed later should be validated when it arrives, not only when it is displayed. Validating early makes the rest of the code able to assume a smaller, safer set of values.

> [!note]+ Validation is not the same as output encoding
>
> Validation decides whether data is acceptable for the application to process. Output encoding makes data safe to display in a particular context. You need both: validation reduces bad data, and encoding prevents good-but-dangerous-looking data from becoming code. See [[Output-Encoding]].

## Allowlisting versus denylisting

This is the single most important decision in validation.

- Allowlisting defines the set of acceptable values and rejects everything else. Examples: an integer between 1 and 100; a country code from a fixed list; a file extension from an approved set; a string matching a strict pattern.

- Denylisting defines bad values and rejects those, allowing everything else. Examples: blocking the word `<script>`, blocking a few shell metacharacters, blocking known malicious extensions.

Denylisting fails because the space of bad values is larger than anyone can enumerate. Attackers use case variations, encodings, alternate syntax, and creative characters. A filter that blocks `<script>` can be bypassed with `<ScRiPt>`, an encoded form, or a different tag with an event handler. Allowlisting succeeds because the valid set is usually small and well defined: a numeric field has one valid format, a country code comes from a known list.

```mermaid
flowchart TD
    A["Value arrives at trust boundary"] --> B{"Matches allowlist?"}
    B -->|"Yes"| C["Accept and continue"]
    B -->|"No"| D["Reject with generic error"]
    E["Value arrives"] --> F{"Matches denylist?"}
    F -->|"No"| G["Accept - dangerous unknowns pass"]
    F -->|"Yes"| H["Reject - but many bypasses exist"]
```

The left path is the secure design: anything not explicitly permitted is rejected. The right path shows why denylisting is fragile; countless values are not on the list but are still harmful.

## Types of validation checks

Good validation applies several checks in order.

1. Canonicalisation first. Convert the value to its simplest, standard form before checking it. For a URL path, decode percent-encodings and resolve `..` segments. For text, normalise Unicode. If you validate before canonicalising, an attacker can encode a value so it passes the check and is decoded later into something dangerous.

2. Type. Confirm the value is the expected type: an integer where an integer is needed, a list where a list is needed. Many frameworks coerce strings automatically, so be explicit.

3. Length and range. Limit string length and numeric bounds. This prevents resource-exhaustion attacks and catches absurd values early.

4. Format. Match against a strict pattern or parse with a well-tested parser, such as an email or date parser. Avoid overly complex regular expressions that are themselves hard to reason about.

5. Semantics. Check that the value makes sense for the operation: a quantity must be positive, a date must be in an allowed window, a role must be one the system defines.

6. Business rules. Checks such as "the user has enough balance" or "the order is still open" are validation too, in the broad sense.

## Canonicalisation in detail

Canonicalisation is the process of reducing a value to a single standard representation. It matters because the same logical value can have many encodings.

Examples of tricky representations:

- URL encoding: `%2e%2e%2f` decodes to `../`, which in a file path can escape a directory.
- Double encoding: `%252e%252e` decodes once to `%2e%2e`, which may decode again to `..` if the application decodes twice.
- Unicode: different byte sequences can represent visually identical characters, and normalisation can change a string after a check.
- Path shortcuts: `./`, `../`, and redundant separators can change the meaning of a path.

Rule: decode and normalise once, using the platform's own functions, then validate the canonical result, and never decode again after validation. If a value must later be decoded by another layer, validate the final form that layer will see.

For file paths specifically, the safest approach is not to validate a path string at all but to map user input to a known identifier and construct the path server-side, then resolve it and confirm it remains under an allowed root. See [[Path-Traversal-Fundamentals]] for the attack side.

## Validation at trust boundaries in an application

A typical web application has several boundaries, and each needs validation appropriate to what crosses it.

| Boundary | Data | Validation focus |
|---|---|---|
| Browser to server | Parameters, headers, cookies, JSON | Type, length, format, allowlists; never trust client-side checks |
| Server to database | Values used in queries | Parameterised access; validate semantic constraints before the query |
| Server to filesystem | Filenames, paths, upload content | Derive paths server-side; check content type and size; store outside web root |
| Server to third-party API | Outgoing and incoming messages | Schema validation of responses; strict construction of requests |
| One user to another | Shared data and links | Authorisation plus validation; treat stored user content as untrusted on output |

Notice that validation and authorisation are different. Validation asks "is this value acceptable?" Authorisation asks "may this user do this?" You need both; a well-formed value can still be a request to read someone else's record. See [[Authorization-Security]].

## Worked example 1: Python numeric and choice validation

Scenario: a lab function sets a user's age and country from request parameters.

Vulnerable code:

```python
# VULNERABLE - lab demonstration only
def set_profile(params):
    age = params["age"]
    country = params["country"]
    if age > 0:                      # age may be a string; comparison can fail or misbehave
        save_age(age)
    if country not in ["", None]:    # denylist-style check: almost anything passes
        save_country(country)
```

Why it is vulnerable, line by line:

- `age = params["age"]` takes a value directly from request data without checking its type.
- `if age > 0` may raise a type error for a string, or accept a huge number. There is no upper bound and no explicit integer conversion.
- `country = params["country"]` is accepted if it is not empty, which is a weak denylist. An attacker can supply an arbitrary string, including markup or an unexpected code, which may be stored and reflected elsewhere.
- `save_age` and `save_country` receive unvalidated values, so every downstream function must defend itself.

Corrected code:

```python
# CORRECTED - allowlist, type, range, canonicalisation
ALLOWED_COUNTRIES = {"US", "GB", "DE", "JP"}

def set_profile(params):
    raw_age = params.get("age", "")
    if not raw_age.isdigit():            # allowlist: digits only
        raise ValueError("age must be a positive integer")
    age = int(raw_age)                   # explicit type conversion
    if not 1 <= age <= 120:              # range check
        raise ValueError("age out of range")

    country = params.get("country", "").strip().upper()  # canonicalise
    if country not in ALLOWED_COUNTRIES: # allowlist against fixed set
        raise ValueError("country not permitted")

    save_age(age)
    save_country(country)
    return age, country
```

Line by line:

- `ALLOWED_COUNTRIES` is the explicit set of acceptable values. Adding a country is a deliberate change.
- `raw_age.isdigit()` accepts only digit characters, rejecting signs, decimals, and text.
- `int(raw_age)` converts the now-safe string to the correct type.
- `1 <= age <= 120` enforces both lower and upper bounds.
- `.strip().upper()` canonicalises the country by removing whitespace and standardising case before the check.
- `country not in ALLOWED_COUNTRIES` rejects anything outside the fixed set.
- Exceptions reject invalid input early, and only validated values reach the save functions.

How to test the fix:

```python
# pytest style, lab only
def test_valid_profile():
    assert set_profile({"age": "30", "country": " de "}) == (30, "DE")

def test_invalid_age():
    for bad in ["-5", "abc", "999", "1.5"]:
        try:
            set_profile({"age": bad, "country": "US"})
            assert False, "should have raised"
        except ValueError:
            pass

def test_invalid_country():
    try:
        set_profile({"age": "30", "country": "<script>"})
        assert False, "should have raised"
    except ValueError:
        pass
```

The first test proves normal input still works and demonstrates canonicalisation of ` de ` to `DE`. The others prove that out-of-range, non-numeric, and markup values are rejected. These tests would fail against the vulnerable version.

## Worked example 2: Django form and model validation

Django provides forms that centralise validation, which is preferable to hand-written checks in a view. The key is to use them and not bypass them.

Vulnerable view:

```python
# VULNERABLE - lab demonstration only
from django.http import JsonResponse

def create_note(request):
    title = request.POST["title"]
    body = request.POST["body"]
    note = Note.objects.create(title=title, body=body, owner_id=request.POST["owner_id"])
    return JsonResponse({"id": note.id})
```

Why it is vulnerable:

- Values are taken straight from `request.POST` with no form validation, so there is no length limit, type check, or canonicalisation.
- `owner_id` comes from the request, so an attacker can attribute a note to another user. That is an authorisation flaw as well as a validation flaw; see [[Authorization-Security]].
- Unvalidated `title` and `body` are stored and later displayed; if templates do not escape correctly, this becomes stored XSS. Encoding is handled in [[Output-Encoding]].

Corrected version using a form:

```python
# CORRECTED - Django form with allowlists and server-derived owner
from django import forms
from django.http import JsonResponse
from django.contrib.auth.decorators import login_required

class NoteForm(forms.Form):
    title = forms.CharField(max_length=100, strip=True)
    body = forms.CharField(max_length=10000, strip=True)

    def clean_title(self):
        title = self.cleaned_data["title"]
        if any(ch in title for ch in "<>"):
            raise forms.ValidationError("angle brackets are not allowed in titles")
        return title

@login_required
def create_note(request):
    form = NoteForm(request.POST)
    if not form.is_valid():
        return JsonResponse({"errors": form.errors}, status=400)
    note = Note.objects.create(
        title=form.cleaned_data["title"],
        body=form.cleaned_data["body"],
        owner=request.user,          # identity from the session, not the request body
    )
    return JsonResponse({"id": note.id})
```

Line by line:

- `NoteForm` declares the expected fields with `max_length`, which enforces length and converts to the right type.
- `strip=True` canonicalises leading and trailing whitespace.
- `clean_title` adds a custom semantic check. In a real application a richer rule may apply; the point is that there is one place for it.
- `form.is_valid()` runs all validators; invalid input returns a 400 with field errors and never reaches the database.
- `owner=request.user` derives identity from the authenticated session, removing the client-controlled `owner_id`.
- Only `cleaned_data` is used, which is the validated output of the form.

How to test in the lab: use Django's test client with two dummy users. Log in as user A, POST a note with `owner_id` set to user B, and assert the created note's owner is A and that B has no such note. POST a title longer than 100 characters and assert a 400 response. POST a title containing `<script>` and assert the custom validator rejects it. These tests fail against the vulnerable version.

## Common mistakes

- Validating only in JavaScript. The client is controlled by the attacker; server-side validation is mandatory.
- Validating before canonicalising. Encoded values can pass a naive check.
- Using denylists for format. They are always bypassable in principle.
- Rejecting everything with a generic 500 error. Invalid input should produce a clear, safe 400 response without internal detail; see [[Error-Handling]].
- Assuming a framework validates everything. Django forms and serializers validate only what you declare; raw `request.POST` usage bypasses them.
- Forgetting files. Uploaded files need type detection by content, size limits, and safe storage; extension checks alone are insufficient.
- Treating validation as a substitute for parameterised queries or output encoding. Each control addresses a different step.

## Limitations

Validation cannot make every dangerous value safe. Rich text, for example, legitimately contains markup and must be handled by a sanitiser and context-aware encoding rather than rejected. Validation also cannot detect authorisation problems, and it cannot protect against flaws in the validation logic itself. Keep it as one layer among secure design, encoding, parameterised access, authorisation, and testing.

## Verification checklist

For each new input in your code, confirm: canonical form is established before checks; type, length, and format are enforced with allowlists; validation runs on the server at the boundary; downstream code uses only validated values; and at least one negative test proves that hostile input is rejected. Record the test alongside the code so a future change cannot silently remove it.

## Summary

Input validation checks data at trust boundaries against a known-good definition. Allowlisting beats denylisting because the valid set is bounded. Checks should canonicalise first, then verify type, length, range, format, semantics, and business rules. The Python example shows how explicit digit checks, integer conversion, bounds, and a fixed country set replace weak checks; the Django example shows how forms centralise validation and how the owner must come from the session. Test both normal and hostile input, and remember that validation complements but does not replace authorisation, parameterised access, and output encoding.

## References

- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [OWASP Cross-Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [OWASP Application Security Verification Standard 4.0.3](https://owasp.org/www-project-application-security-verification-standard/) — OWASP, 2021. Accessed 2026-11-23.
- [Django Documentation: Forms](https://docs.djangoproject.com/en/stable/topics/forms/) — Django Software Foundation, current. Accessed 2026-11-23.
- [OWASP Top 10:2021](https://owasp.org/www-project-top-ten/) — OWASP, 2021. Accessed 2026-11-23.
