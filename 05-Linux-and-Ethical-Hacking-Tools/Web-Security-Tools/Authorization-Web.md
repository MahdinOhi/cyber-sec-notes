---
title: Web Authorization Testing
aliases:
  - Authorization Web
  - Access Control Testing
tags:
  - web-security
  - authorization
  - access-control
  - tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Web Authorization Testing

> [!info]+ Key idea
>
> Authorization decides what an authenticated user is allowed to do. Testing it means asking whether a request that should be denied is nevertheless accepted, by changing identifiers, roles, paths, methods, or parameters while keeping a valid session.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What authorization means

Authorization is the set of rules that determine whether a request is permitted. It happens after authentication, so the server usually knows who the user is. A correct system checks that rule on every request, not just when a menu is drawn. A user who can see a link is not proof that the underlying request is protected.

Two broad categories are worth naming. Vertical access control separates roles, such as a normal user and an administrator. Horizontal access control separates users at the same role, such as two customers who should each see only their own orders. A failure in the first category is privilege escalation. A failure in the second is often called an insecure direct object reference, because the request refers directly to an object such as a numeric record identifier.

> [!note]+ Domain boundaries
>
> The design of access control systems is in `11-Identity-and-Access-Management/`. The vulnerability theory and impact are in `07-Web-Security/ (see 07-Web-Security/README.md)`. This note is about how to observe and test authorization with tools.

## The authorization decision

A server makes an authorization decision by combining several pieces of information: the authenticated identity from the session, the requested resource, the action being attempted, and sometimes contextual facts such as time or location. In a well designed application, the decision is made on the server using data the user cannot change.

The diagram below shows where the decision sits in a request.

```mermaid
flowchart TD
    A["Request arrives with a session token"] --> B["Server identifies the user"]
    B --> C["Server reads the requested object and action"]
    C --> D["Authorization rule is evaluated"]
    D --> E{"Rule allows the request"}
    E -->|yes| F["Server performs the action"]
    E -->|no| G["Server returns a denial response"]
    F --> H["Response returns through Burp"]
    G --> H
```

The tester's job is to find requests where the rule is missing, incomplete, or based on a value the client controls. The diamond in the diagram is not visible, so it must be inferred from responses.

## Mapping protected functionality

Start by browsing the local application as a normal user with Burp running. Visit every page and exercise every button. HTTP history then contains a map of the endpoints the application exposes.

Next, identify requests that contain an identifier. Common patterns include a number in the path, a number in a query parameter, a username in a parameter, a document name, or a hidden field in a form. Each is a candidate for a horizontal test.

Then identify requests that correspond to administrative actions. These may not be linked from the normal user interface, but they appear in history if you briefly browse with a higher privileged lab account. Record the exact method, path, and parameters. A tester can later replay those requests using the lower privileged session.

> [!warning]+ Use two lab accounts only
>
> Create two ordinary accounts and one administrator account inside your own lab application. Never use accounts from a real system. Keep the passwords simple and dummy, and do not test authorization against anything outside the isolated lab network.

## Testing horizontal access control

The standard test is to replace your own identifier with another user's identifier while keeping your session token.

1. Log in as lab user A and find a request that returns A's data, such as `/profile?id=1`.
2. Send it to Repeater.
3. Change the identifier from 1 to the value belonging to lab user B.
4. Send the request and read the response.
5. If B's data appears, authorization is broken.

The same idea applies when the identifier is in the path, in a JSON body, or in a hidden form field. If the application uses several identifiers, change one at a time.

A useful variation is to remove the identifier entirely. Some applications fall back to the session user when it is missing, which reveals that the identifier was decorative. Another variation is to add a second identifier with the same name. Parsers differ on whether they use the first or last value, and a weak check may validate one while the application uses the other.

## Testing vertical access control

Vertical tests use a request that belongs to a higher role.

Log in as the lab administrator and perform an administrative action. Copy the request from HTTP history into Repeater. Then replace the session token with the one from a normal user session and resend. If the action succeeds, the endpoint relies on the interface hiding it rather than on a server side check.

A second vertical test changes a role value in the request. Some applications include a hidden field or a JSON property such as `role` or `isAdmin`. Change it from user to admin in Repeater. If the response changes, the server trusts client supplied role data. This is a serious design flaw and should be reported clearly.

A third vertical test changes the HTTP method. An application may protect GET requests but forget to protect a POST or DELETE variant of the same path. The official Burp testing workflow includes checking supported HTTP methods for exactly this reason.

## Command line examples

Curl reproduces an authorization test without a browser.

```bash
# Access your own profile with your session
curl -i -b lab-jar.txt "http://127.0.0.1:8080/profile?id=1"

# Request another lab user's profile with the same session
curl -i -b lab-jar.txt "http://127.0.0.1:8080/profile?id=2"

# Try an administrative path with the normal user session
curl -i -b lab-jar.txt "http://127.0.0.1:8080/admin/users"

# Try a different method on a protected path
curl -i -X DELETE -b lab-jar.txt "http://127.0.0.1:8080/profile?id=2"
```

The `-b` flag supplies the saved session cookies, so the only variable is the path or method. All targets are local lab addresses. Do not run these commands against a system you do not own.

## Security analysis

Authorization failures arise from several recurring design mistakes.

Relying on the client interface is the most common. If a link is hidden, developers may assume the request cannot be made. A proxy proves otherwise.

Trusting a client supplied identity is the next. A role field, a user identifier, or a flag in a request is data from an untrusted source. The server must derive identity from the session instead.

Checking only some paths is another. A rule may cover the primary endpoint but not an export function, an API version, or a legacy route. Mapping all endpoints is therefore essential.

Inconsistent parsing creates subtler issues. If one component validates an identifier and another component reads it, duplicate parameters or encoded variants can slip through. This requires raw request editing to explore.

Detection from a defender perspective means logging denied access attempts, watching for requests where the object identifier differs from the session owner, and alerting on administrative paths accessed by ordinary roles. Mitigation means a central authorization check on every request, server side identity, and consistent handling of all parameter locations.

## Edition specific capabilities

Manual authorization testing needs only the proxy, HTTP history, Repeater, and the message editor, all of which are present in Burp Suite Community Edition. The match and replace feature can spoof request headers such as X-Forwarded-For and is documented by PortSwigger as an access control testing technique; it is available in Community. Automated scanning for access control issues is part of the Professional scanner, which the official edition comparison lists as Pro only. Burp Collaborator and the global search function are also Pro capabilities. Do not write lab instructions that assume them.

Session handling rules can help maintain two different sessions during testing, but they are listed under session settings and should be treated as a Professional capability unless confirmed in your installation. In Community Edition, switch cookie values manually in Repeater or use two browser profiles.

## Advanced topics

Insecure direct object references are not always numeric. A UUID, a filename, or a base64 encoded value may still be guessable or may still refer to another user's object. Decode opaque values with Decoder before deciding that they are safe.

Parameter based access control refers to a design where the role or tenant is passed in a parameter rather than derived from the session. Test by changing that parameter. Multi tenant applications often use a tenant identifier this way, and a mismatch can expose an entire organisation's data.

Mass assignment occurs when an application binds request fields directly to an internal object. Including a field such as role or owner that the form never displayed may change internal state. Test only in a lab and record the exact request.

Cross domain and cross origin rules interact with authorization. A request may be authorized by the application but blocked by the browser, or the reverse. Same-Origin-Policy and CORS explain the browser side, which is separate from server authorization.

## Common mistakes

A frequent error is changing both the session cookie and the object identifier at once, which tests nothing. Keep the session fixed and change only the object. Another is concluding that a 403 response proves safety; some applications return 403 for the first request but allow a variant with a different method or parameter location. A third is forgetting to restore the original identifier in a shared Repeater tab, which then contaminates later tests.

## Cleanup

Close Repeater tabs containing other users' data, delete saved response files, clear the lab browser profiles, and restore the virtual machine snapshot. Do not include real personal data in notes or reports; lab data only.

## Historical background and vocabulary

Access control has been studied since the earliest multi user computers. Two classical models are still useful. Discretionary access control lets the owner of a resource decide who may use it. Mandatory access control applies system wide rules that users cannot override. Web applications usually implement a simpler role based model, where each account has one or more roles and each endpoint requires a role.

The terminology matters for precise reporting. An insecure direct object reference is a request that names an object the server should have checked, such as a record number. Missing function level access control is an endpoint that should be restricted but is not. Privilege escalation is the act of obtaining rights above the assigned role. Horizontal escalation crosses between users at the same role; vertical escalation crosses to a higher role.

Early web applications often relied on obscurity, hiding administrative links from ordinary users. A proxy makes that approach fail immediately. Modern frameworks provide authorization middleware, but a developer must still apply it to every endpoint, including exports, legacy routes, and API variants.

## A complete access control test in the lab

Consider a local application with two ordinary accounts and one administrator account. The tester logs in as the administrator and performs an administrative action, such as viewing a user list. The request is captured in HTTP history and sent to Repeater.

The tester then logs in as an ordinary user, captures that session's cookie, and pastes it into the administrative request in place of the administrator cookie. If the user list still appears, the endpoint lacks function level access control. The tester records the exact request and both responses.

Next the tester logs in as ordinary user A and captures a request for a profile with identifier 1. The identifier is changed to the value belonging to ordinary user B. If B's details appear, horizontal access control is broken. The tester confirms the result by replaying the request twice.

A third test adds a second identifier with the same name. If the application validates one occurrence and uses the other, the response may reveal data despite a check. This requires raw request editing and is a good exercise in careful manipulation.

A fourth test changes the method from GET to POST or DELETE on the same path. A rule that covers only GET leaves the other methods open. Each of these tests changes one feature and produces a labelled pair of messages for the report.

## Detection and remediation guidance

From the defender side, a central authorization check is the reliable fix. Instead of decorating individual handlers, an application can enforce a policy layer that every request must pass. That reduces the chance of an endpoint being forgotten.

Logs should record denials as well as successes. A user repeatedly requesting identifiers that do not belong to them is a strong signal. A low privilege account requesting administrative paths is another. Alerting on these patterns catches both attacks and careless testing.

Uniform denial responses matter too. If a denied request returns a distinct body with the word forbidden, an attacker can map protected endpoints quickly. A generic response reduces the information available.

## Limitations and misconceptions

A 403 response does not prove that access control is correct. It proves that this particular request was denied. Variants with a different method, parameter location, encoding, or session state may still be accepted. A tester should try a small set of variants before concluding that a control holds.

Another misconception is that an identifier must be unguessable to be safe. A long random identifier slows enumeration but does not replace authorization. If the server does not check ownership, a valid identifier obtained from any source is enough.

A third misconception is that a client side role flag is harmless because it is hidden. Hidden values are still sent in requests and can be changed by a proxy. The server must never derive privileges from them.

## Keeping two sessions straight

When testing with two accounts, label every Repeater tab with the account name and the identifier used. A tab that contains another user's identifier but your own session cookie is the most useful evidence in an access control finding, but only if you can explain which account was which. Write it down at the time of the test rather than reconstructing it later.

## Closing note on verification

After applying a fix, replay the exact request that succeeded before. A fix is verified only when the same request now returns a denial. This is the clearest evidence that the authorization check changed.

## Where to go next

Read [[Authentication-Web]], [[Sessions-Web]], [[Request-Manipulation]], and [[Match-and-Replace]]. The vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [OWASP Testing Guide: Authorization Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/) — OWASP, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy: Access control](https://portswigger.net/web-security/access-control) — PortSwigger, current. Accessed 2026-11-25.
- [Burp: Spoofing your IP address using match and replace](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/access-controls/using-match-and-replace) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Target scope documentation](https://portswigger.net/burp/documentation/desktop/tools/target/scope) — PortSwigger, current. Accessed 2026-11-25.
