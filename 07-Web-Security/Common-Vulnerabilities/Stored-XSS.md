---
title: Stored XSS
aliases:
  - Persistent XSS
  - Stored Cross-Site Scripting
tags:
  - web-security
  - xss
  - stored
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Stored XSS

> [!info]+ Key idea
>
> Stored XSS happens when an attacker saves a payload in the application and the application later shows it to other users without encoding. The victim does not need a crafted link. The fix is context-aware encoding at every output point.

## 1. Fundamentals

Stored XSS is also called persistent XSS. The attacker submits data that the application saves. Later, another user opens a page that displays the saved data. The browser parses it and runs the injected code. The attack waits in the application like a trap.

The storage can be a database row, a file, a cache entry, or a message in a queue. The key property is persistence. The payload is not tied to one request. This makes stored XSS more dangerous than [[Reflected-XSS]].

### 1.1 Where payloads are stored

Common locations include comment fields, user profiles, product reviews, chat messages, and support tickets. Any place where one user writes content that another user reads is a candidate. Administrative pages are also risky because an administrator views attacker content with high privileges.

### 1.2 Comparison with reflected XSS

The two families differ in delivery.

| Property | Reflected XSS | Stored XSS |
|---|---|---|
| Payload lifetime | One request | Persistent |
| Victim requirement | Must follow crafted request | Must view affected page |
| Discovery | Easier to spot in response | Requires two-stage test |
| Typical severity | High | Often higher |

Both are fixed the same way. Encode at the output boundary.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not upload payloads to any system you do not own or have written permission to assess.

### 1.3 A short history

Stored XSS was demonstrated on early guestbooks and forums. Those features let users post HTML. The application stored it and showed it to visitors. The lesson generalised to every user-generated field. Modern frameworks escape by default, but stored data is often rendered in multiple places. A single unsafe output point reopens the flaw.

## 2. Technical internals

### 2.1 The two-stage flow

Stored XSS has two stages. In the write stage, the attacker submits the value. The application stores it. In the read stage, a victim requests a page. The application reads the value and writes it into the response. The browser parses the response and executes code.

The write stage may look harmless. The value might be stored as plain text. The danger appears in the read stage. This is why input filtering alone is not a fix. The same stored value may be rendered in many contexts.

The two stages can be far apart in time. A comment written today may be viewed months later. A payload may be designed to activate only when a particular administrator opens the page. This delayed nature makes discovery harder. Defensive review must cover both stages.

The write stage can have several entry points. A value may be submitted through a web form, an API call, or an import. If one entry point sanitizes and another does not, the attacker uses the weaker one. Store the raw value and rely on output encoding. That makes the number of places to protect smaller and clearer.

### 2.2 Request and response flow

The diagram separates the two stages.

```mermaid
flowchart TD
    A["Attacker submits value"] --> B["Application stores value"]
    B --> C["Database holds value"]
    D["Victim requests page"] --> E["Application reads value"]
    E --> F["Value written into response"]
    F --> G["Browser parses and executes"]
    F -. "Injection point" .-> H["Missing output encoding"]
    H --> G
```

The injection point is in the read stage. That is where the fix belongs.

### 2.3 Vulnerable and secure code in Flask

```python
# Label: deliberately vulnerable Flask comment display, lab use only.
from flask import Flask, request

app = Flask(__name__)

@app.route("/comment-vulnerable", methods=["POST"])
def comment_vulnerable():
    body = request.form.get("body", "")
    store_comment(body)
    return "<div>" + body + "</div>"

# Label: secure Flask comment display with escaping.
from markupsafe import escape

@app.route("/comment-safe", methods=["POST"])
def comment_safe():
    body = request.form.get("body", "")
    store_comment(body)
    return "<div>" + str(escape(body)) + "</div>"
```

The vulnerable handler writes the body into the response without escaping. The secure handler escapes it. In a real application, the read handler also needs escaping because another user sees the stored value later.

The function `store_comment` stands for a database write. It does not sanitize the value. This is intentional in the example. Storing the raw value is correct when every output encodes it. If the write function escaped the value, the stored text would contain entity references. A future output in a different context would then be wrong.

Notice that both handlers return the comment immediately after storing it. The person who submitted the comment sees the response. The more important reader is another user who loads the comment later. A complete fix covers both responses.

### 2.4 Django model and template

```python
# Label: Django model for a dummy comment.
from django.db import models

class Comment(models.Model):
    body = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
```

```html
<!-- Label: insecure template with the safe filter. -->
<div>{{ comment.body|safe }}</div>

<!-- Label: secure template using default escaping. -->
<div>{{ comment.body }}</div>
```

The `safe` filter disables escaping. Remove it. The default template behaviour escapes the value. Never mark user content as safe.

Django autoescaping applies to variables in templates. It does not apply to strings built in Python and passed through `mark_safe`. It does not apply inside a `{% autoescape off %}` block. Search for both patterns during review. A single block can expose every variable inside it.

The model definition stores plain text. That is correct. The database should hold what the user wrote. The presentation layer decides how to display it. Separation of storage and presentation is a good design principle.

### 2.5 Express.js with a template engine

```javascript
// Label: deliberately vulnerable Express comment route, lab use only.
app.post("/comment-vulnerable", async (req, res) => {
  const body = req.body.body;
  await storeComment(body);
  res.send("<div>" + body + "</div>");
});

// Label: secure Express comment route.
app.post("/comment-safe", async (req, res) => {
  const body = String(req.body.body || "");
  await storeComment(body);
  res.render("comment", { body: body });
});
```

The secure version uses a template that escapes the value. The read route must do the same.

The `storeComment` helper does not modify the value. It writes the text as provided. The render step is where protection happens. This is the same pattern as the Flask example. Keeping storage and rendering separate makes the security model easy to understand. Each output chooses the encoding that fits its context.

A common Express mistake is to use `res.send` for JSON by mistake. When the value is an object, Express sends JSON. When it is a string, Express sends HTML. This difference can surprise a developer. Always set the content type explicitly for APIs and use a template for pages.

## 3. Security analysis

### 3.1 Root cause

The root cause is rendering stored data without encoding for the output context. Storage is not a trust boundary. Data from a database is still attacker-controlled if a user wrote it.

### 3.2 Affected component

The affected components are the write endpoint, the storage layer, and every read endpoint. A write endpoint may accept the value safely. A single read endpoint that forgets encoding is enough.

### 3.3 Prerequisites

The attacker needs a place to submit content and a page where others see it. Some applications require moderation. If moderation rejects markup, the risk drops. Moderation is not a fix because it can be bypassed.

### 3.4 Impact

The impact is broader than reflected XSS. The attacker does not need to trick a victim into following a link. Any user who visits the affected page is hit. If an administrator visits, the attacker may gain administrative actions.

A stored payload can also damage data integrity. Script running in an administrator session can call application APIs. It can change records, add users, or delete content. These actions are authorised because the session is real. The application cannot distinguish them from legitimate actions performed by the administrator.

### 3.5 Detection

Static analysis finds safe filters and string-built HTML. Code review finds every read endpoint. Dynamic testing submits a harmless marker and then views the page as another user. Check the page source and the DOM.

## 4. Prevention and mitigation

### 4.1 Primary control

Encode at every output point. Use template autoescaping. Keep the stored value in its original form so each output can encode it for its context. Do not pre-escape at write time.

### 4.2 Sanitization for rich text

If users must submit rich text, use a trusted sanitizer on output. A sanitizer allows a small set of tags and removes dangerous attributes. It is more complex than encoding. Use a maintained library. See [[Trusted-Types-and-Sanitization]].

### 4.3 Secondary controls

- Apply a Content Security Policy.
- Set cookies HttpOnly.
- Use moderation where appropriate.
- Restrict who can view sensitive content.
- Keep frameworks patched.

### 4.4 Common mistakes

A common mistake is to escape on input. Pre-escaped data can be double-escaped or used in a different context. Another is to trust data because it passed validation at write time. Validation can be bypassed by a different write path.

## 5. Practical implementation in the lab

### 5.1 Environment

Run Flask on `127.0.0.1` with a small in-memory store. Use two browser sessions or two users to simulate attacker and victim. Use dummy comments only.

```python
# Label: local lab demonstration call.
comment_safe(body="dummy comment")
```

Expected illustrative output:

```html
<div>dummy comment</div>
```

This output is illustrative. It was not captured from a live service.

### 5.2 Testing the stored path

In your own lab, submit a comment containing a harmless marker with an angle bracket. Open the page that displays comments. Inspect the source. The vulnerable path shows markup. The secure path shows escaped text. Record both.

### 5.3 Verification checklist

1. Confirm no safe filter is applied to stored content.
2. Confirm every read endpoint escapes output.
3. Confirm rich text uses a trusted sanitizer.
4. Confirm a CSP is present.
5. Confirm cookies are HttpOnly.

### 5.4 Troubleshooting the lab

- If entities appear as text, check for double encoding.
- If markup appears, check for a safe filter.
- If the comment is missing, check the store.

## 6. Advanced topics

### 6.1 Multiple output contexts

A stored comment may appear in a list, in a notification email, and in a JSON API. Each output needs its own handling. HTML text needs entity encoding. An email body may need different escaping. A JSON API should return the raw value and let the client encode it.

### 6.2 Worm behaviour

A stored payload can replicate. It can post new comments on behalf of every victim who views it. This creates a self-spreading worm. History provides examples on social platforms. The fix is still output encoding at every write point.

### 6.3 Third-party content

Content from external systems is untrusted. A feed or integration may deliver attacker data. Sanitize or encode it before display. Treat it the same as a user comment.

### 6.4 Secure development practices

List every place where user content is displayed. Add a test for each with a marker string. Review rich-text features carefully. Use a CSP to limit the impact of a missed point.

### 6.5 Defense in depth summary

Output encoding is the primary control. Sanitization, CSP, and HttpOnly cookies support it. Only encoding at every output removes the root cause.

Stored XSS belongs to the injection family in the OWASP Top 10 2025. See [[XSS-Overview]] for the family view. The client-side form is in [[DOM-Based-XSS]]. Encoding rules are in [[Context-Sensitive-Output-Encoding]]. Rich-text handling is in [[Trusted-Types-and-Sanitization]].

### 6.6 Storage locations in detail

A database is the most common store. A relational table may hold the comment text. A document database may hold a field in a user profile. A cache may hold a rendered fragment. A message queue may hold a notification that is later displayed. A file may hold a log or a generated report. Each of these can carry a payload into a future page.

Caches deserve special attention. A rendered fragment may be generated once and served many times. If the fragment contains an encoded value, it is safe. If it contains raw user content, every user who receives the cached fragment is affected. Clear cache entries after a fix so old fragments do not persist.

Logs are a store too. If a management page displays log entries, an attacker can place content in a log through a request. See [[Log-Injection]]. The log display must encode the value.

### 6.7 Threat scenarios

Consider a support ticket system. An attacker opens a ticket with a payload in the description. An agent opens the ticket in an administrative page. Script runs with the agent's session. It can read other tickets and change their status. The attacker did not need to know the agent's address. The storage did the work.

Consider a product review. An attacker posts a review containing a payload. Every shopper who views the product runs it. The script can rewrite the checkout form to send payment details elsewhere. The trust users place in the shop makes the attack convincing.

Consider a chat application. A payload in one message can run in every participant's browser. If the application stores message history, the payload persists. New participants are affected when they load history.

### 6.8 Moderation and its limits

Some teams rely on moderation. A human or a filter reviews content before it is shown. This reduces risk but is not a control. A filter may miss an encoding trick. A moderator may approve hostile content by mistake. A second write path may skip moderation entirely. Encoding at output is reliable because it applies to every path.

### 6.9 Detection engineering

Log the source of stored content and the output context where it is shown. Alert when a value contains markup in a text field. Alert when a stored field is displayed in more contexts than expected. In tests, submit a marker and then view every page that shows it. Maintain a map of write endpoint to read endpoints. This map makes review systematic.

### 6.10 Testing matrix

Use a small matrix when testing your own application.

| Store | Output context | Expected secure result |
|---|---|---|
| Comment text | HTML text | Escaped text |
| Profile field | Attribute | Escaped inside quotes |
| Review body | JSON API | Raw value, client encodes |
| Notification | Email | Escaped for email context |
| Log entry | Admin page | Escaped text |

Record where the marker appears. A secure result never changes the parse tree in any context.

### 6.11 Remediation workflow

Find the write endpoint and list every read endpoint. Fix the output encoding in each. Remove safe filters. If rich text is required, add a trusted sanitiser on output. Add regression tests that submit a marker and assert escaped output. Clear affected cache entries. Deploy. Review other write endpoints for the same pattern.

## 7. Summary

Stored XSS waits in the application and strikes other users. The fix is encoding at every output point, not filtering at input. Use template autoescaping and a trusted sanitizer for rich text. Test only in a local lab.

> [!important]+ Key takeaway
>
> Data from a database is not trusted data. Encode it for the context where it is displayed.

## 8. Operational Notes

### 8.1 Write-to-read map

Build a map from each write endpoint to every read endpoint. A comment may appear in a list, a notification, and an email. Each output needs encoding. The map makes review systematic and prevents a missed view.

### 8.2 Cache invalidation

After a fix, clear cached fragments that contain unsafe content. A cached page can keep serving a payload after deployment. Confirm that caches are purged. Test the live path, not only the source.

### 8.3 Lab evidence

Record the store, the output context, and the marker result. State that pages are illustrative if you did not capture them. Note whether two user sessions were used.

## 9. Review and Response

### 9.1 Data lifetime

Stored content outlives the request that created it. A payload may sit in the database for months. A fix must cover every read path, not only the page where the flaw was found. Search for the field name across templates and API serialisers. A read path you miss becomes a delayed incident.

### 9.2 Multi-tenant considerations

A payload written by one tenant may be displayed to another. The impact crosses a tenant boundary. Review tenant filters together with output encoding. A correct tenant filter does not stop stored markup from being rendered. Both controls are needed.

### 9.3 Response sequence

List every read endpoint for the stored field. Add encoding at each output. Remove safe filters. Add a marker test that writes and then reads through each path. Clear any cached fragments. Deploy a Content Security Policy. Review the write endpoints for validation gaps as a supporting measure.

### 9.4 Verification detail

Open the page as a different user from the one who wrote the content. This proves the stored path, not just the immediate response. Inspect the page source and the final DOM. Confirm the marker appears as text. Repeat for every read endpoint in the map.

## References

- [OWASP Stored XSS](https://owasp.org/www-community/attacks/xss/#stored-xss-attack) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [PortSwigger Stored XSS](https://portswigger.net/web-security/cross-site-scripting/stored) — PortSwigger. Version: current. Accessed 2026-11-26.
- [Django templates: autoescaping](https://docs.djangoproject.com/en/5.1/ref/templates/language/#automatic-html-escaping) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [DOMPurify documentation](https://github.com/cure53/DOMPurify) — Cure53. Version: current. Accessed 2026-11-26.
- [OWASP HTML Sanitization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML_Sanitization_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
