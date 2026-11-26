---
title: Forced Browsing
aliases:
  - Forced Browsing Attack
  - Direct URL Access
tags:
  - web-security
  - access-control
  - reconnaissance
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Forced Browsing

> [!info]+ Key idea
>
> Forced browsing means requesting a uniform resource locator (URL) directly, without following the application's intended navigation. It exposes pages and files that are hidden only by links or by client-side controls. The fix is server-side authorization on every resource, not hiding the path.

## 1. Definition and purpose

Forced browsing is a technique for reaching resources by guessing or knowing their addresses. An application may hide an administrative page by not linking to it. An attacker requests the path directly and, if no server check exists, sees the page.

The technique also covers guessing names of files, directories, backups, and older versions of pages. A developer may leave `/admin`, `/backup`, or `/old-login` on the server. Hiding the link does not remove the resource.

> [!note+] Relationship to other terms
>
>Forced browsing is a method. The flaw it exploits is missing authorization, covered in [[Missing-Authorization-Checks]]. When the target is an administrative function, see [[Insecure-Administrative-Endpoints]]. When the target is another user's object, see [[IDOR]].

### Why hiding fails

The browser is under the user's control. A user can type any address, replay a saved request, or edit a request with an intercepting proxy. The server receives a normal request. If it answers based only on whether the path exists, the hidden resource is public.

## 2. Fundamentals: what can be discovered

Forced browsing targets several kinds of resource.

- Unlinked pages: an admin dashboard or a report that no menu reveals.
- Static files: backups, source archives, configuration files, and logs placed in the web root.
- Old versions: `/login-v2`, `/api-old`, or a copy used during a migration.
- Default locations: framework admin paths, documentation, and monitoring endpoints.
- Directory listings: a server that shows file names when no index page exists.

```mermaid
flowchart TD
  A["Attacker builds candidate paths"] --> B["Request each path directly"]
  B --> C["Server checks authorization?"]
  C -->|No| D["Resource returned"]
  C -->|Yes| E["Return 403 or 404"]
  D --> F["Attacker gains access"]
```

The diagram shows the single decision. Hiding the link never replaces that decision.

## 3. Technical internals: discovery methods

### Word lists

An attacker uses a list of common paths and submits them in a loop. A small list finds many admin panels. This is a lab technique only when run against systems you own.

### Response comparison

A `404` usually means the path does not exist. A `403` means it exists but access is denied. A `200` means access succeeded. Attackers compare status codes, response lengths, and headers to map the application. Keeping error responses uniform reduces this leakage. See [[Information-Disclosure]].

### Client-side code inspection

JavaScript bundles often contain route names and API paths. Reading the bundle reveals endpoints that the interface never displays. This is a legitimate part of a local review.

### Referrer and history

Old links appear in search engine results, browser history, and shared messages. A path that was once public may still work.

### HTTP method variation

A path may block `GET` but accept `POST`, `PUT`, or a custom method. Authorization must apply to every method.

## 4. Root cause and affected components

The root cause is relying on discoverability as a control. The application equates "not linked" with "not accessible".

Affected components:

- Routers without a default authorization policy.
- Static file serving from a broad directory.
- Deployment scripts that copy backups into the web root.
- Legacy applications kept online after migration.
- Error pages that distinguish missing from forbidden.
- Search indexing of internal paths.

## 5. Prerequisites and impact

The attacker needs to guess or learn a path and send a request. No special access is required. Automated tools make the guessing cheap.

Impact depends on the resource. An unlinked admin page may give full control. A backup file may expose source code and credentials. A directory listing may reveal sensitive file names. Forced browsing is often the first step in a larger attack chain.

## 6. Request and response flow

Illustrative probing requests to a local lab host:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:3000
```

```http
GET /backup.zip HTTP/1.1
Host: 127.0.0.1:3000
```

```http
GET /api-v1/users HTTP/1.1
Host: 127.0.0.1:3000
```

A secure server returns `403` or `404` for all three when the caller lacks permission, with a uniform response body. These examples are illustrative and target only a lab host.

## 7. Detection

Testing in an authorized lab:

1. List every route from the framework's route table.
2. For each route, send a request as an unauthenticated user and as a low-privilege user.
3. Confirm denial where expected.
4. Request common backup and configuration paths from a local word list.
5. Check directory listing behaviour with a request to a directory without an index file.
6. Compare error responses for missing and forbidden paths.
7. Inspect client bundles for hidden routes and test them.

Illustrative local probe:

```bash
for path in admin backup.zip api-v1 .git/config; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "http://127.0.0.1:3000/$path")
  echo "$path $code"
done
```

This sends four candidate paths to the lab host and prints status codes. It performs no attack against a real system.

## 8. Prevention and mitigation

### Prevention

- Apply a default authorization policy to all routes, including static files.
- Deny by default and add explicit allow rules.
- Keep backups, source archives, and configuration outside the web root.
- Remove legacy applications and old API versions when they are no longer needed.
- Disable directory listings on the web server.
- Make error responses uniform so path existence is not obvious.
- Protect administrative paths with a role gate. See [[Insecure-Administrative-Endpoints]].
- Add route enumeration tests that confirm each endpoint has a policy.
- Use a web application firewall as a secondary layer, not the main control.

### Mitigation

Remove exposed files, patch missing checks, rotate any credentials found in exposed files, review logs for access to the paths, and notify users if data was exposed.

## 9. Practical implementation

### Vulnerable Express.js routing

```javascript
// VULNERABLE - lab demonstration only.
const express = require("express");
const app = express();

app.use(express.static("public"));          // serves everything in public
app.get("/admin", (req, res) => res.send("Admin panel"));  // no check
app.get("/export", (req, res) => res.json(allUsers()));    // no check
```

The interface hides the links, but the paths work. A backup file placed in `public` is served too.

### Corrected Express.js routing

```javascript
// CORRECTED - default deny and explicit protection.
function requireAuth(req, res, next) {
  if (!req.session.userId) return res.status(404).send("not found");
  next();
}

function requireAdmin(req, res, next) {
  if (!req.auth || !req.auth.roles.includes("admin")) {
    return res.status(404).send("not found");
  }
  next();
}

app.use("/assets", express.static("public/assets"));   // narrow static root

app.get("/admin", requireAuth, requireAdmin, (req, res) => {
  res.send("Admin panel");
});

app.get("/export", requireAuth, requireAdmin, (req, res) => {
  res.json(allUsers());
});

app.use((req, res) => res.status(404).send("not found"));
```

The static root is narrowed to assets. Admin routes carry both gates. The final handler denies unmatched paths uniformly. Returning `404` rather than `403` avoids confirming path existence.

### Django middleware guard

```python
# CORRECTED - middleware that protects a path prefix by default.
from django.http import HttpResponseNotFound

class AdminGuardMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        if request.path.startswith("/admin/"):
            if not request.user.is_authenticated or not request.user.is_staff:
                return HttpResponseNotFound("not found")
        return self.get_response(request)
```

Add the middleware to `MIDDLEWARE` in settings. Keep normal Django admin protections in place. Middleware is a convenient layer; the view should still assume no implicit trust.

### Safe static configuration in Django

```python
# CORRECTED - keep sensitive files out of the served tree.
STATIC_ROOT = BASE_DIR / "collected-static"
STATIC_URL = "/static/"
# Do not place backups or .env files under STATIC_ROOT or MEDIA_ROOT.
```

Static and media roots must contain only files meant for public or authenticated delivery.

## 10. Testing method

1. Start the local app on `127.0.0.1` with dummy data.
2. Run the path loop above with a short local word list.
3. Confirm admin and export paths deny low-privilege callers.
4. Place a dummy file in the static root and confirm only intended files are served.
5. Request a directory without an index file and confirm no listing appears.
6. Compare responses for a nonexistent path and a forbidden path.
7. Inspect the client bundle for hidden routes and test each one.

Illustrative directory check:

```bash
curl -s -i http://127.0.0.1:3000/assets/ | head -n 12
```

A secure server does not show a list of files. This targets only the lab host.

## 11. Advanced considerations

Single-page applications often route on the client. The server must still protect the application programming interface (API) behind those routes. A client-side redirect away from an admin view is a user experience feature, not authorization.

Cloud object storage introduces similar issues. A bucket with a guessable name and public read access exposes backups. Treat storage policies as part of the access control design and audit them regularly.

Search engines index old paths. If an internal page was once public, it may appear in results. Fix the access control first, then request removal from the index. Doing it in the opposite order leaves the resource exposed.

> [!important]+ Key takeaway
>
>A hidden link is not a control. Request every resource directly and verify server-side authorization. Deny by default, narrow static file roots, remove legacy paths, and keep error responses uniform. Test with a short local path list in every release.

## 12. Summary

Forced browsing requests hidden or guessed URLs directly. It exposes unlinked admin pages, backups, old versions, and directory listings. The root cause is treating obscurity as authorization. Detect with route enumeration and local path lists. Prevent with default-deny policies, narrow static roots, uniform errors, and cleanup of legacy files. Test only on systems you own.

## Background and discovery history

Forced browsing grew out of manual web testing in the early 2000s. Testers learned that guessing addresses often revealed pages that no menu linked to. The technique was formalised in testing guides and remains part of OWASP WSTG. It is a discovery method rather than a vulnerability name; the underlying flaw is missing authorization.

The rise of single-page applications changed the surface but not the principle. Route names appear in JavaScript bundles. API paths can be read from network logs. An attacker who knows a path can call it directly, regardless of whether the interface offers a button.

Search engines and browser history add another discovery source. A path that was public during testing may still be indexed. Removing the link does not remove the resource.

## Worked example in a local lab

A lab application has an unlinked `/admin/reports` route and a backup archive placed in the static directory. A student uses a short local word list to request candidate paths and records status codes. The admin route returns data and the backup downloads, confirming forced browsing exposure.

After the fix, the admin route requires a role and the static root is narrowed to an assets folder. The student reruns the list and all candidate paths return 404 or 403. Directory listing is disabled.

Illustrative path sweep:

```bash
for p in admin/reports backup.zip api-v1 .git/config; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "http://127.0.0.1:3000/$p")
  echo "$p $code"
done
```

This targets only the lab host. Expected results after the fix are denial codes.

## Static file and deployment hygiene

A web root should contain only files meant for delivery. Backups, environment files, source archives, and repository metadata must live outside it. Deployment scripts often copy more than intended, so review the build output rather than the source tree.

Directory listings should be disabled. A listing reveals file names that help an attacker choose the next request. A request to a directory without an index page should return a denial, not a list.

Legacy applications need explicit cleanup. An old API version left online after a migration may lack current controls. Remove it or protect it with the same policy as the current version.

## Response uniformity

Status codes leak information. A 404 suggests a path does not exist; a 403 suggests it does. Returning a uniform 404 for both missing and forbidden paths reduces this signal. See [[Information-Disclosure]] for the wider topic.

Error bodies should also be uniform. A message naming a framework or a file path helps an attacker. Keep details in private logs.

## Comparison with related techniques

| Technique | What it targets | Underlying flaw |
|---|---|---|
| Forced browsing | Hidden paths and files | Missing authorization or exposure |
| Enumeration | Valid accounts | Uniformity failures |
| Fuzzing | Unexpected inputs | Weak validation |
| Directory brute force | File names | Misconfiguration |

The techniques often combine. A word list finds the path; a missing check grants access.

## Common mistakes and misconceptions

- Hiding a link and assuming the route is safe.
- Serving the whole project directory as static files.
- Leaving debug consoles in production builds.
- Allowing directory listings.
- Returning distinct errors for missing and forbidden paths.
- Forgetting to remove old API versions.

## Defence in depth checklist

1. Apply default-deny policies to all routes.
2. Narrow static file roots.
3. Disable directory listings.
4. Remove backups and metadata from the served tree.
5. Delete legacy endpoints or protect them.
6. Keep error responses uniform.
7. Test a short local path list in continuous integration.
8. Review client bundles for hidden paths.

## Deployment and operational notes

Review the build output rather than the source tree. Deployment scripts often copy more files than intended. A backup or environment file in the output is exposed even if it is not in the repository's web folder.

Route tables are a useful inventory. Compare them with the paths your policies protect. Any route without a policy is a candidate for forced browsing exposure.

A short local word list is enough for a release check. It finds admin paths, backups, and old API versions. Run it against the lab deployment and confirm every candidate is denied.

## Trade-offs and residual risk

Returning 404 for forbidden paths hides existence but complicates debugging. Log the real reason privately with a correlation identifier. Support staff can look it up without exposing the distinction to attackers.

Legacy applications are expensive to fix. If an old API must stay online, place it behind the same policy layer as the current one rather than leaving it unguarded.

## Worked observation

Request an unlinked admin path and a backup file in the lab. Record the status codes. After narrowing the static root and adding a role gate, repeat the requests. Both should be denied. Then request a directory without an index and confirm no listing appears.

## Review checklist

1. Apply default-deny policies to all routes.
2. Narrow static file roots.
3. Disable directory listings.
4. Remove backups and metadata from the served tree.
5. Delete or protect legacy endpoints.
6. Keep error responses uniform.
7. Test a short local path list.

## Detailed review notes

Forced browsing is a technique rather than a single flaw. It means requesting an address directly instead of following the links the application offers. This works because a link is only a convenience. The server receives a request for a path and decides what to return based on its routing and authorization rules. If the rules allow the path, hiding the link provides no protection.

The resources found this way fall into several groups. Unlinked administrative pages are the most serious. Backup archives, environment files, and source copies are next. Old versions of endpoints left online after a migration form a third group. Directory listings reveal file names and make the other groups easier to find. Each group needs a different corrective action.

A word list is the basic tool. It contains candidate paths that are common in web applications. Sending those paths to a lab deployment and recording status codes reveals what is reachable. This is safe only on systems you own. Use a short list in a release check so that regressions are caught without a full assessment.

Response codes carry information. A code meaning not found suggests the path is absent. A code meaning forbidden suggests it exists and is protected. Returning a uniform response for both cases removes the signal. Keep the real reason in a private log with a correlation identifier so support staff can still diagnose problems.

Static file configuration is a common source of exposure. A web root that points at the whole project directory serves configuration files and backups. Narrow the root to a folder containing only files meant for delivery. Disable directory listings so a request to a folder without an index does not reveal its contents.

Legacy endpoints are harder. An old API version may lack the controls added to the current one. The cleanest fix is removal. If removal is impossible, put the old version behind the same middleware and policy layer as the current version. Leaving it exposed because nobody remembers who uses it is not acceptable.

Review client bundles as well. JavaScript often contains route names and API paths that the interface never displays. These are not secret. Treat them as an inventory of paths that need authorization checks. Add each discovered path to the release sweep.

## Final note

Rerun the short path sweep after each deployment change. A new route or a change to static file configuration can expose a path that was previously denied. Keep the same list so results are comparable over time.

## References

- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide: Testing for Bypassing Authorization Schema](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Access control vulnerabilities](https://portswigger.net/web-security/access-control) — PortSwigger. Accessed 2026-11-26.
- [Express.js static middleware documentation](https://expressjs.com/en/starter/static-files.html) — Express.js project. Accessed 2026-11-26.
- [Django MIDDLEWARE setting documentation](https://docs.djangoproject.com/en/5.2/ref/settings/#middleware) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [OWASP Forced Browsing attack description](https://owasp.org/www-community/attacks/Forced_browsing) — OWASP. Accessed 2026-11-26.
- [NIST Special Publication 800-53: Access Control family](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-26.
