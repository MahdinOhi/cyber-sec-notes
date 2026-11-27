---
title: Django Documentation
module: References and Resources
category: Platform Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - django
  - web-framework
  - secure-coding
url: https://docs.djangoproject.com/
related_modules:
  - "07-Web-Security"
  - "08-Penetration-Testing"
  - "11-Identity-and-Access-Management"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# Django Documentation

> [!info]+ Key idea
>
> The official Django documentation explains how to build web applications with the framework and includes detailed security and deployment guidance. This note shows how to navigate it and which pages matter for web security study.

> [!note]+ Observed version path
>
> On 2026-11-27, the documentation root redirected to `/en/6.1/`. That is the path observed during verification. Use the version selector on the site to read the version installed in your lab, because the current stable path changes over time.

## Introduction

Django is a Python web framework that provides an object relational mapper, URL routing, templates, forms, authentication, and an administrative interface. Its documentation is published by the Django Software Foundation at `docs.djangoproject.com`.

The documentation is unusually useful for security study because the framework takes responsibility for several common web vulnerabilities. Its templates escape output by default. Its forms and models provide patterns for validation. Its authentication system handles sessions and passwords. The security guide explains the protection the framework provides and the responsibilities that remain with the developer.

A learner should not treat the framework as a substitute for understanding vulnerabilities. The OWASP material in `[[OWASP-Documentation]]` explains the risks. The Django documentation explains how this framework addresses them. Reading both gives a complete picture.

## Reference record

| Field | Value |
|---|---|
| Official organization | Django Software Foundation |
| Documentation name | Django documentation |
| Official URL | https://docs.djangoproject.com/ |
| Purpose | Document framework concepts, APIs, deployment, and security guidance |
| Main sections | Tutorial, topic guide, how-to guides, reference, release notes, FAQ, getting help |
| Important technical topics | Models, migrations, views, templates, forms, authentication, middleware, deployment, security |
| Version information | Versioned URL paths such as `/en/6.1/`; the observed path was recorded on 2026-11-27 |
| Target audience | Python web developers, application security learners, lab builders |
| Recommended starting point | Tutorial first, then the security guide and deployment checklist |
| Related vault modules | `07-Web-Security`, `08-Penetration-Testing`, `11-Identity-and-Access-Management`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Fast release cycle; third-party packages are not covered; framework defaults do not remove deployment responsibility |
| Last verified | 2026-11-27 |

## Main sections

### Tutorial

The tutorial builds a small application in sequence. It introduces projects, applications, models, the admin site, views, templates, and forms. A learner with basic Python can follow it. The tutorial is the correct entry point because later guides assume its vocabulary.

### Topic guide

The topic guide explains each subsystem in depth. It covers models and databases, views and URL routing, templates, forms, authentication, administration, and internationalization. The security topic is part of this guide. It discusses cross-site scripting, cross-site request forgery, SQL injection, clickjacking, SSL, and host header validation.

### How-to guides

How-to guides solve specific tasks. Examples include writing a custom middleware, using a database transaction, deploying with a particular server, and integrating authentication. A learner should use these after the tutorial, when a concrete task appears.

### Reference

The reference section gives exact API details. It documents model fields, query set methods, settings, template tags, and request and response objects. It is not written as a narrative. Use it as a lookup tool.

### Release notes and upgrade guide

Release notes list changes, deprecations, and removal of features. The upgrade guide explains how to move between versions. These pages matter because framework APIs change. A tutorial written for an older release may use a setting that no longer exists.

## Important technical topics

### Security guide

The security guide is the most important section for this vault. It explains what Django protects by default and what the developer must handle. Default template output escaping reduces cross-site scripting risk. Built-in cross-site request forgery protection requires a token in forms. The database layer uses parameterized queries, which reduces injection risk.

The guide also explains what Django does not protect. A developer can disable escaping, mark content as safe incorrectly, or build a query with raw SQL. Secure defaults are not absolute protection. This is the same lesson found in OWASP material.

### Authentication and sessions

Django's authentication system covers users, groups, permissions, password hashing, and session handling. A learner in `11-Identity-and-Access-Management` should read this section alongside the NIST digital identity guidance in `[[NIST-Publications]]`. The framework documents the mechanics. NIST explains the assurance concepts.

### Models and migrations

Models define application data. Migrations propagate schema changes. The documentation explains how queries are built and how the object relational mapper avoids common injection patterns. A learner should also understand the underlying SQL, which is documented in `[[PostgreSQL-Documentation]]` or `[[MySQL-Documentation]]`.

### Deployment checklist

The deployment checklist lists settings that must be reviewed before a public release. It includes debug mode, allowed hosts, secret keys, secure cookies, and transport security. This is a practical artifact. A learner can use it as a review template for a lab application.

> [!warning]+ Debug mode
>
> Running with debug enabled on a public server exposes internal details. The deployment checklist addresses this explicitly. Use debug only in an isolated development environment.

## Navigating the documentation

The following diagram shows the route from a security question to a framework rule.

```mermaid
flowchart TD
  A["Web security question"] --> B["Read the OWASP risk description"]
  B --> C["Open the Django security guide"]
  C --> D["Find the framework mechanism"]
  D --> E{"Default or manual protection"}
  E -->|Default| F["Verify the default in a lab"]
  E -->|Manual| G["Apply the documented setting"]
  F --> H["Test with a proxy"]
  G --> H
  H --> I["Record the version"]
```

The diagram starts with OWASP because the risk should be understood before the framework mechanism. It ends with a proxy test because behaviour matters more than assumption. A learner can use Burp Suite or OWASP ZAP in a local lab to observe headers and responses.

A practical sequence for cross-site request forgery looks like this. Read the OWASP cheat sheet on that topic. Open the Django security guide and find the framework mechanism. Check that the template includes the token. Submit a form in the lab and inspect the request. Record the framework version.

```text
https://docs.djangoproject.com/
https://docs.djangoproject.com/en/stable/topics/security/
https://docs.djangoproject.com/en/stable/howto/deployment/checklist/
```

The `stable` path always points to the current stable release. The version-specific path is better for a reproducible note.

## Important pages for practical implementation

| Page or pattern | What it gives you | When to use it |
|---|---|---|
| Tutorial | Guided application build | First contact with the framework |
| Security guide | Default protections and developer duties | Web security study |
| Deployment checklist | Pre-release settings review | Lab deployment exercises |
| Authentication documentation | Users, sessions, permissions | Identity work |
| Models and query documentation | Data access and ORM behaviour | Database work |
| Release notes | Changes and deprecations | Version upgrades |
| Version selector | Documentation for your installed release | Every study session |

## Practical example

A learner wants to confirm that a template escapes output. The documentation path is short. Open the security guide and read the cross-site scripting section. Build a small local page that displays a value containing angle brackets. View the response in a browser and in a proxy. Compare the raw response with the rendered page.

```text
1. Read the Django security guide section
2. Create a synthetic value in the lab
3. Render it in a template
4. Inspect the response body
5. Record the framework version
```

No specific response body is fabricated. The result depends on how the template is written. The documentation gives the rule; the lab shows whether the rule was applied.

## Target audience and prerequisites

The tutorial suits learners with basic Python. The security guide suits readers who know what cross-site scripting and request forgery are. A learner should complete the OWASP overview in `[[OWASP-Documentation]]` before reading the security guide closely.

## Reliability and limitations

The Django documentation is a primary source maintained by the framework team. Its release cycle is fast. A page from one version may not match another. Always use the version selector. Record the version in your lab notes.

The documentation covers Django itself. It does not cover every third-party package you may install. A package that handles authentication or file upload has its own documentation and its own security record. Evaluate those separately.

Framework defaults reduce risk but do not remove it. The security guide says this explicitly. A developer can still create a vulnerability by overriding a safe default. This is a key lesson for web security learners.

## Recommended starting point

Read the tutorial once. Then read the security guide from beginning to end. It is shorter than a formal standard and directly relevant to web security work. Finish with the deployment checklist. Use the checklist as a review tool whenever you deploy a lab application.

If your goal is identity work, read the authentication documentation next. If your goal is testing, move to `[[Burp-Suite-Documentation]]` or `[[OWASP-ZAP-Documentation]]` and test a local application.

## Related vault notes

- [[Python-Documentation]] — the language documentation behind the framework.
- [[OWASP-Documentation]] — the risk vocabulary used in the security guide.
- [[PostgreSQL-Documentation]] — the database documentation for a common Django backend.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `07-Web-Security/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Does Django prevent SQL injection automatically? The object relational mapper builds parameterized queries. Raw SQL and some custom queries can still be unsafe. Read the security guide for the exact limits.

Does the framework handle cross-site request forgery by default? It provides protection that must be used correctly in templates and views. Read the documented mechanism and verify it in a lab.

Which documentation version should I use? Use the version that matches your installed framework. The `stable` path is convenient but changes over time.

## Common mistakes

The first mistake is reading a tutorial for a different version. Framework APIs change between releases. A setting in an old guide may have been removed. Use the version selector and record the version in your lab notes.

The second mistake is assuming that a framework default applies everywhere. Default template escaping reduces one risk. A developer can override it, mark content as safe, or use a raw query. The security guide explains those cases. Read it before claiming that the framework prevents a vulnerability.

The third mistake is deploying a lab application with debug enabled. Debug output exposes internal details. The deployment checklist exists to catch this and similar mistakes. Run through it before exposing an application, even in a lab.

The fourth mistake is treating client-side validation as security. A form may reject bad input in the browser. A tester can bypass the browser. Server-side validation is required. The documentation explains the form behaviour; OWASP material explains the risk.

## Practice plan

A learner can use the documentation in a steady cycle. Read one tutorial chapter. Build the small application it describes. Read the matching topic guide. Then open the deployment checklist and review one setting. Record the framework version and the setting you changed.

For web security study, pair each framework mechanism with an OWASP category. Read the Django cross-site request forgery mechanism and then the OWASP cheat sheet. Read the template escaping rules and then the OWASP cross-site scripting material. Read the object relational mapper query rules and then the SQL injection prevention guide. This pairing connects implementation to risk.

For identity study, read the authentication documentation and create one restricted user in the lab. Test what that user can see. Then compare the framework model with the assurance concepts in the NIST guidance described in `[[NIST-Publications]]`.

Keep the lab local. A vulnerable practice application should never be exposed to a public interface. Snapshot the environment before changing settings.

## Deep dive: the security material in detail

### The security guide

The security guide begins with a statement about the framework's role. It then addresses cross-site scripting, cross-site request forgery, SQL injection, clickjacking, and transport security. For each topic it describes the protection provided and the way a developer can defeat it. That second part is the most valuable. A learner learns that safe defaults are conditional.

Cross-site scripting protection depends on output escaping in templates. A developer can mark a value as safe, which disables the protection. The guide explains when that is appropriate. Cross-site request forgery protection depends on a token. A view that skips the token check removes the protection. The guide names the exact mechanism.

### The deployment checklist

The deployment checklist is a short list of settings that should be reviewed before release. Debug mode is the best-known item. Allowed hosts, secure cookies, and transport settings appear as well. A learner can use the checklist as a review template for any lab deployment.

The checklist is not a security guarantee. It covers framework settings. It does not cover operating system hardening, network controls, or application logic. Pair it with `[[CIS-Documentation]]` for the host and `[[OWASP-Documentation]]` for the application.

### Versions and upgrades

The documentation provides release notes and an upgrade guide. A learner moving between versions should read both. Deprecated features may still work but can be removed later. A lab note that records the framework version makes it possible to understand why an old example fails.

The `stable` path is convenient for reading current guidance. The version-specific path is better for a note that must remain accurate. Record which one you used.

### Framework and risk vocabulary

Django documentation describes mechanisms. OWASP documentation describes risks. A learner needs both. When the security guide discusses output escaping, open the OWASP cross-site scripting material. When it discusses request tokens, open the request forgery cheat sheet. When it discusses raw queries, open the SQL injection cheat sheet.

This pairing is the main study method recommended in this vault. The framework page tells you what to change. The risk page tells you why it matters. The lab tells you whether you changed it correctly.

## Questions learners ask

Which path should I bookmark? Use the version-specific path for the framework you installed. The `stable` path is convenient but moves with each release. A note that records the version is easier to check later.

Does the framework prevent SQL injection? The object relational mapper builds parameterized queries. Raw SQL and dynamic fragments can still be unsafe. The security guide explains the limit. Always read the guide before making a claim.

Do I need a database before starting? The tutorial uses a database. A learner can follow it with a local database in a lab. The database documentation in this folder explains the underlying concepts.

Can I deploy a lab application publicly? Not without a full review. Use the deployment checklist and keep the application local for learning. Exposing a practice application can create real risk.

## References

- [Django documentation](https://docs.djangoproject.com/) — Django Software Foundation. Accessed 2026-11-27.
- [Django security guide](https://docs.djangoproject.com/en/stable/topics/security/) — Django Software Foundation. Recorded as a stable-path reference on 2026-11-27.
