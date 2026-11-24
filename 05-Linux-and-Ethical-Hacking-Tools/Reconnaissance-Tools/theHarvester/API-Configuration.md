---
title: theHarvester API Configuration
aliases:
  - theHarvester API Keys
  - theHarvester api-keys.yaml
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - theharvester
  - configuration
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# theHarvester API Configuration

> [!info]+ Key idea
>
> Many theHarvester sources now require API credentials, which are stored in a dedicated key file rather than hard-coded in source code, so configuring keys correctly determines how many sources are available and how safely secrets are handled.

## Why API configuration matters

Early versions of theHarvester relied heavily on scraping public web pages. Over time, providers tightened access and introduced official APIs with authentication. In current releases, a significant share of useful sources require an API key. A run with no keys configured still works, but it draws from a smaller pool and may miss high-value data.

Configuration is also a security responsibility. API keys identify you to a provider, may be billed, and are often tied to an account. A leaked key can be abused or can exhaust a quota. Keeping keys out of scripts, notes, screenshots, and version control is therefore part of using the tool properly.

This note explains where keys live, how to configure them, how to verify that a source is working, and how to handle secrets responsibly. The broader source families are described in [[Search-Engine-Sources]] and [[Public-Data-Sources]].

## Where keys are stored

theHarvester uses a dedicated API-key file, traditionally named `api-keys.yaml` and located in the tool's installation or configuration area. The repository typically ships an example file that you copy and fill in. The exact path and even the configuration mechanism can change between major versions, so check the documentation for your release and inspect the installed files rather than assuming a location.

A typical setup sequence is:

```bash
cd theHarvester
find . -name "api-keys*.yaml" -print
cp theHarvester/lib/api-keys.yaml.example theHarvester/lib/api-keys.yaml
chmod 0600 theHarvester/lib/api-keys.yaml
```

Purpose: locate the example key file, create a working copy, and restrict its permissions. Prerequisites: a source checkout of theHarvester. The `find` command locates the example file in case the path differs in your version. `cp` creates your working file; `chmod 0600` makes it readable and writable only by you. Expected output: a new `api-keys.yaml` you can edit. Common errors: copying the wrong example, editing a system-wide file without permission, or forgetting to restrict permissions. Verification: open the file and confirm the structure before adding keys. Security note: never commit this file to version control. If the exact path differs in your release, use the path reported by `find`.

> [!warning]+ Version and path uncertainty
>
> The location and format of the key file have changed across theHarvester releases, and the example above is illustrative. Always locate the actual example file in your installation and follow the documentation that matches your version. Treat any specific path in this note as a starting point, not a guarantee.

## The structure of a key file

The key file is YAML, a human-readable format using indentation. Each provider has an entry, and the value is the credential or a set of credentials. An illustrative shape is:

```yaml
api_keys:
  shodan: "REPLACE_WITH_YOUR_KEY"
  securitytrails: "REPLACE_WITH_YOUR_KEY"
  otx: "REPLACE_WITH_YOUR_KEY"
```

This example shows three named providers with placeholder values. In practice, the exact keys and nesting depend on the release, so copy the shipped example and replace only the values. Placeholders in documentation are deliberate: never publish real keys. YAML requires spaces for indentation, not tabs, and a misplaced colon or quote can make the file unreadable.

Some providers require more than a single token, such as a key and a secret or a refresh token. The shipped example shows the expected shape for each. Fill only the sources you actually intend to use; leaving placeholders in unused entries is harmless, but it is cleaner to remove them.

## Obtaining keys legitimately

Obtain keys by registering directly with the provider under its terms. Use an account dedicated to security testing where the provider allows it, and read the acceptable-use policy before automating queries. Free tiers often have daily or per-minute limits; paid tiers increase limits but cost money. Do not share keys between people if the provider's terms forbid it, and never use credentials found in leaked databases or public repositories.

Rotate a key if you suspect exposure. Most providers offer a dashboard where a key can be revoked and reissued. Treat rotation as routine hygiene rather than an admission of failure.

## Verifying configuration

After adding a key, confirm the source actually works. Select that source by name and run against a small authorized domain:

```bash
theHarvester -d lab.example -l 20 -b <source-name> -f /tmp/key-test
```

Purpose: test one API-backed source in isolation. Syntax: `-d` authorized domain, `-l` small limit, `-b` the exact source name from help, `-f` output path. Required privileges: none. Expected output: findings from that source, or a clear error if authentication failed. Common errors: a misspelled source name, a key that was not saved in the expected file, a key with insufficient permissions, or a provider that is temporarily unavailable. Security implications: the query goes to the provider under your account. Verification: check the provider's dashboard for request activity, and confirm the report contains the expected category of findings. Replace `<source-name>` with a valid name from `theHarvester -h`; the placeholder is not a real source.

Testing one source at a time is much faster than diagnosing a `all` run, because you can immediately tell whether the key works. Once individual sources are verified, a combined run is safe to attempt.

## Selecting sources after configuration

Use the source-selection flag with exact names from your installed help. Named selection has three benefits: results are reproducible, a surprising finding can be attributed to a provider, and a failing source can be excluded without disabling everything. Running `all` is convenient for a first broad pass, but in some versions a source with missing credentials is simply skipped, which means your result set silently lacks coverage. Document which sources actually responded.

If a source repeatedly fails, disable it for routine runs and note the gap. Coverage is a claim you make in a report, and that claim must match the sources that were active.

## Secret handling and storage

Treat the key file as sensitive data. Set restrictive permissions, keep it out of version control, and avoid copying it into shared directories. When writing documentation or teaching material, use obvious placeholders such as the ones in this note. Never paste a real key into a chat, an issue report, or a screenshot.

Be mindful of backups and cloud sync. A key file in a synced folder may be copied to devices you do not control. Prefer a location under your home directory with appropriate permissions, and include the key file name in a version-control ignore file if you keep the tool's source in a repository.

If the tool's optional web interface is used, treat it as a local service. Do not expose it to untrusted networks, because it can trigger queries using your configured keys.

## Privacy, terms, and rate limits

Keys tie activity to an account, so providers can see what you query. That is normal, but it means you should only query domains you are authorized to investigate. Respect rate limits; a key that hammers an API may be suspended, and aggressive automated querying is poor practice regardless of whether a limit is documented. Space out recurring runs and use modest result limits.

Some sources return personal-style information. Collecting it requires a lawful purpose and proportionate handling. Keep the data focused on the authorized domain and do not repurpose it.

## Troubleshooting API configuration

When a source contributes nothing, check whether a key is required and present. Verify the key value has no stray whitespace or quotes. Confirm the file is the one your version actually reads; the location is a common source of confusion. Test the source in isolation as shown above. If authentication still fails, check the provider dashboard for an expired or revoked key. If the provider returns rate-limit errors, pause and reduce query frequency. A source that used to work but stopped after a tool upgrade may have been renamed or removed; confirm with help. More general diagnostics are in [[Troubleshooting-Harvester]].

## Performance considerations

API-backed sources are usually fast but limited. Asynchronous execution means many sources run at once, which can consume a daily quota quickly if you use `all` repeatedly. Configure only the keys you need for the task, use named source selection, and set a sensible result limit. Monitor usage at the provider dashboard so you understand the cost of your runs.

## Automation

Scripts should reference the protected key file rather than embedding credentials. When scheduling runs, choose sources and limits that stay within quota, and log which sources responded so coverage is documented. If a key rotates, update one file rather than editing multiple scripts. These patterns are developed in [[Automation-Harvester]].

## Summary

API configuration determines which theHarvester sources are available and how safely credentials are handled. Keys live in a dedicated YAML file whose exact location varies by version, so locate the shipped example and follow it. Obtain keys legitimately, restrict file permissions, test each source in isolation, respect rate limits and terms, and never expose real credentials in documentation or shared channels. A small set of verified sources is more valuable than a long list of configured keys that silently fail.

## Worked example: onboarding one credentialed source

Adding a source should be a small, verifiable process rather than a mysterious edit. This example shows the pattern for one API-backed source, with names and paths adapted to your installed version.

First, locate the shipped example file and copy it:

```bash
find . -name "api-keys*.yaml" -print
cp <example-path> <working-path>
chmod 0600 <working-path>
```

Replace the placeholders with paths reported by `find`. Purpose: create a private working key file from the official example. Expected output: a file you can edit. Verification: confirm the permissions with `ls -l`.

Second, register with the provider through its official site. Read the acceptable-use policy, understand the free quota, and create a dedicated account if the provider permits it. Copy the key into the appropriate field in the working file, replacing the placeholder. Do not paste the key anywhere else.

Third, test the source in isolation against an authorized domain with a small limit, as shown earlier. Purpose: confirm authentication and parsing. Expected output: findings from that source, or a clear error. Common errors: a key in the wrong field, a file your version does not read, a missing dependency, or a provider outage.

Fourth, record the source name, the date, and the quota terms in your engagement notes. You now know that this source works and under what conditions. If it later fails, the record tells you whether to suspect the key, the quota, or a provider change.

Finally, add the source to your routine selection only if its unique contribution justified the effort. A source that needs a key but adds no new findings for your targets is not worth the credential and quota cost.

## Key rotation and incident response

Keys leak. They appear in screenshots, logs, shared scripts, and version-control history. Treat rotation as routine: keep a short list of where each key is stored, know how to revoke it in the provider dashboard, and replace it promptly if exposure is suspected. If a key appears in a public repository, revoke it immediately; removal from the repository is not enough because clones and caches persist.

When you rotate, update one file rather than many scripts. This is the main reason to reference the key file from automation instead of embedding values. A script that reads a protected file continues to work after rotation, while a script with a hard-coded key requires edits in every copy.

## Common mistakes and misconceptions

A frequent mistake is copying a key file from a colleague or a tutorial. Keys are account credentials and are often non-transferable under provider terms. Obtain your own.

Another misconception is that a configured key guarantees a source works. The provider may change its API, the account may be suspended, or the quota may be exhausted. Verify with an isolated run.

A third mistake is exposing keys in debug output. Some tools print configuration in verbose mode. Scrub logs before sharing them in issues or chats.

## Knowledge check

1. Where are API keys stored? Answer: in a dedicated key file whose exact path depends on the version.
2. Why test a source in isolation? Answer: to confirm the key works and attribute any failure to that provider.
3. What should you do if a key is exposed? Answer: revoke and reissue it immediately.
4. Why avoid embedding keys in scripts? Answer: rotation then requires editing every copy, and scripts are easily shared.
5. Does a configured key guarantee coverage? Answer: no; provider changes and quotas can still block a source.

## Key terms

API key: a token that identifies a caller to a provider, used for authentication and quota tracking.
Endpoint: a specific URL or server interface that accepts queries for a source.
Quota: a limit on the number of requests or results a provider permits in a period.
Rate limiting: a provider's control that restricts how quickly a client may send requests.
Tiered access: a model in which authenticated users receive more data than anonymous ones.
Secret: any credential that grants access and must not be exposed in documentation or logs.
Rotation: the process of revoking a credential and issuing a replacement.
Terms of service: the rules a provider sets for use of its service, including automated access.
Virtual environment: an isolated Python installation that keeps tool dependencies separate from system packages.
Placeholder: an obvious dummy value used in teaching examples so no real credential is published.

## Study notes

Configuration is part of the operational security of reconnaissance. A key is not just a convenience; it is an identity that a provider can audit. Keeping that identity in one protected file, using placeholders everywhere else, and knowing how to rotate it are habits that transfer to every tool you will use later. When you document a run, record which sources were configured and which were skipped, because coverage is a claim you make in the report.

## Quick reference: source onboarding checklist

1. Confirm the tool version and read its help for the current source names.
2. Locate and copy the shipped example key file to a private working file.
3. Restrict permissions with `chmod 0600` on Linux.
4. Register with the provider under its terms and obtain a key legitimately.
5. Insert the key into the correct field, replacing the placeholder only.
6. Test the source in isolation against an authorized domain with a small limit.
7. Record the source name, date, and quota terms in your engagement notes.
8. Enable the source in routine runs only if it adds unique, useful findings.
9. Store the file outside version control and rotate the key if exposure is suspected.
10. Revalidate the source after any tool upgrade, because names and interfaces change.

This checklist turns a fragile manual task into a repeatable one. Each step exists because a common failure was observed: skipped sources from wrong names, rejected keys from wrong fields, silent gaps from untested configuration, and leaked credentials from shared files. Following it costs a few minutes and prevents hours of confused troubleshooting later.

## References

- [theHarvester Documentation](https://theharvester.readthedocs.io/en/latest/) — theHarvester contributors, current. Accessed 2026-11-25.
- [theHarvester Source Repository](https://github.com/laramies/theHarvester) — theHarvester contributors, version 4.11.1, 2026-06-03. Accessed 2026-11-25.
- [YAML 1.2 Specification](https://yaml.org/spec/1.2.2/) — YAML specification authors, current. Accessed 2026-11-25.
- [OWASP: Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [General Data Protection Regulation (Regulation 2016/679)](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — European Union, 2016. Accessed 2026-11-25.
- [MITRE ATT&CK: Search Open Technical Databases (T1596)](https://attack.mitre.org/techniques/T1596/) — MITRE, current. Accessed 2026-11-25.
