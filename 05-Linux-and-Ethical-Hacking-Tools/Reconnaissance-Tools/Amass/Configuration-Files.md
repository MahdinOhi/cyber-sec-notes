---
title: Amass Configuration Files
aliases:
  - Amass Config
  - Amass YAML Settings
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - amass
  - configuration
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Amass Configuration Files

> [!info]+ Key idea
>
> Amass configuration files control scope, data sources, resolvers, timing, output, and credentials in one place, letting you run repeatable, documented enumerations instead of relying on a long list of command-line flags, with precedence rules that decide which setting wins when sources conflict.

## Why configuration matters

Typing a few flags works for a quick experiment. It fails for a real assessment, where you need consistency, documentation, and separation between engagements. A configuration file captures the exact scope and behavior of a run so you can reproduce it later, hand it to a colleague, or attach it to a report. It also keeps secrets such as API keys out of shell history.

Amass configuration centers on YAML, a human-readable data format that uses indentation and key-value pairs. The first thing to know is that the configuration format changed significantly between major versions. Version 4 and version 5 do not use identical file names or key structures. This note describes the concepts and gives illustrative examples, but you must calibrate to the version reported by `amass -version` and the documentation that matches it. Treat every example here as a pattern to adapt, not a file to copy verbatim.

> [!important]+ Version-specific warning
>
> Amass 5.x reorganized data-source configuration compared with 4.x. A configuration that worked on one major version may be ignored or rejected on another. Always consult the documentation for your exact version, and verify that settings took effect with verbose output before trusting a long run.

## Where configuration lives

Amass looks for configuration in a few places. There is a default user-level location, commonly under `~/.config/amass/`, and a per-run directory specified with an option such as `-dir`. A specific configuration file can be passed with a `-config` flag where supported. Command-line flags can also supply settings directly.

Precedence generally follows this order: command-line flags override the configuration file, the configuration file overrides built-in defaults, and environment variables may override or supply secrets depending on the version. Because the exact rule can differ, verify with a short test: set a value in the file, run with and without a conflicting flag, and observe which wins using verbose output.

Keeping each engagement in its own directory is good practice. It prevents one run's graph and logs from mixing with another's, which matters when different scopes and credentials are involved.

## The parts of a configuration

### Scope

Scope is the most important section. It defines which domains Amass is allowed to work with and which names to exclude. Inclusion rules usually list root domains; everything beneath them is considered in scope. Exclusion rules, sometimes called a blacklist, remove specific names even if a data source reports them.

An illustrative scope section looks like this:

```yaml
scope:
  domains:
    - example.com
    - lab.example
  excluded:
    - unrelated.example.net
```

In this example, `example.com` and `lab.example` are authorized roots, while `unrelated.example.net` is explicitly excluded. Only list domains you own or are authorized to test. A broad scope that includes a domain discovered during passive research is a serious authorization mistake, because discovery does not grant permission.

Scope filtering happens early in the pipeline, before events reach the graph and before any active validation, so a correct scope section is your primary safety control. Treat it as such.

### Options and timing

The options section holds behavioral settings such as query limits, timeouts, concurrency, and output preferences. Exact key names vary by release. Representative settings might include a maximum number of DNS queries, a timeout in seconds, and flags controlling recursive expansion.

```yaml
options:
  max_dns_queries: 1000
  timeout: 30
```

In this illustrative block, `max_dns_queries` caps the total DNS work to control noise and load, and `timeout` sets how long the engine waits for a slow operation. Lower values are safer on small systems and in sensitive environments; higher values increase coverage. Confirm the real key names for your version before using them, because misspelled keys are usually ignored silently.

### Data sources and credentials

The data-source section controls which providers are enabled and holds their credentials. In Amass 5.x, sources are managed through the tool's data-source facilities, and credentials are referenced from configuration. In older versions, API keys were placed directly in a block. Because of this divergence, generate a template with your version rather than copying one from memory.

A generic illustration of the idea is:

```yaml
datasources:
  api_keys:
    provider_one: "REPLACE_WITH_YOUR_KEY"
```

This shows the principle: a named provider with a key value. In practice, the exact structure and source names come from your version's documentation. Replace the placeholder with a key you obtained legitimately, and never commit the file to version control. Use a dummy value in all learning material.

Protect the file with permissions:

```bash
chmod 0600 ~/.config/amass/config.yaml
```

This restricts read and write access to your user, which limits exposure of any secret it contains.

### Resolvers

Resolver configuration lists the DNS servers Amass should use. Some versions read a separate file of IP addresses; others accept a list in the main configuration. A trusted local resolver is ideal for lab work because you can inspect its logs. Public resolvers are convenient but log your queries. The mechanics of resolver selection are covered in [[DNS-Resolution-Amass]].

### Output settings

Configuration can specify where results go and in what formats. This is useful for scheduled jobs that should always write to a predictable location. Confirm with your version's documentation whether output settings live in the main configuration or are strictly command-line options. The formats themselves are described in [[Output-Formats-Amass]].

## Creating a configuration safely

A reliable approach is to let the tool generate a starting template, then edit it. Check the version-specific help for a configuration-generation command or a sample file shipped with the package. Copy the sample, reduce it to the settings you understand, and add only what the run needs. A minimal configuration that you understand is safer than a large one copied from the internet.

After editing, validate before a long run. Many YAML parsers will catch indentation errors; Amass itself may report unknown keys in verbose mode. A practical validation sequence is to run a short enumeration with a single small domain and verbose output, then confirm that the expected scope, sources, and limits appear in the log.

```bash
amass enum -config /path/to/config.yaml -d lab.example -v -o /tmp/config-test.txt
```

Purpose: test a configuration with a small authorized domain and verbose output. Syntax assumes the `-config` and `-v` flags in your build. Required privileges: none. Expected output: verbose lines showing configuration and source activity, plus a small result file. Common errors: a misplaced key, an ignored setting due to version mismatch, or a rejected key. Security implications: none beyond normal scope. Verification: read the verbose log to confirm your settings were applied.

## Common mistakes

Several mistakes recur often enough to call out. Listing a domain you do not own in scope is the most serious. Copying a configuration from another version leads to silently ignored keys. Using broad inclusion rules without exclusions can pull shared-certificate domains into results. Placing real API keys in a file that is later shared or committed is a security incident. Leaving defaults for query limits can overwhelm a small resolver. Forgetting to set a working directory can mix results from different engagements.

Another subtle issue is over-filtering. An exclusion that is too broad may remove the very subdomains you wanted to find. After a run, review the exclusion list and confirm it reflects deliberate decisions.

## Secrets management

API keys are credentials. Store them in a file with restrictive permissions, use a dedicated key per tool where the provider allows it, and rotate keys if they may have been exposed. Some environments provide a secret manager or environment variables; use whichever mechanism your version supports and your organization approves. Never place a real key in documentation, a screenshot, or a shared script. When writing learning material, always use obvious placeholders.

## Configuration for passive versus active runs

Two profiles are useful to keep side by side. A passive profile enables only sources that do not contact the target, sets conservative limits, and produces noise-free output suitable for early-stage research. An active profile allows DNS validation and controlled guessing, with explicit resolver settings and rate limits, and is used only after authorization is confirmed.

Keeping these as separate files reduces the chance of accidentally running active techniques during a phase that should be passive. Name them clearly, for example `passive-profile.yaml` and `active-profile.yaml`, and document when each is permitted.

## Troubleshooting configuration

If settings appear to have no effect, check the version first, then check the key names against that version's documentation, then check indentation. YAML is sensitive to spaces, and tabs are not valid indentation. If a source is not working, confirm its credentials and whether it is enabled. If scope filtering behaves unexpectedly, print the effective configuration in verbose mode and examine inclusion and exclusion rules. A configuration that worked last month may stop working if a provider changes its API, so revalidate periodically. See also [[Troubleshooting-Amass]].

## Performance implications

Configuration directly affects performance. Query limits, timeouts, concurrency, and the number of enabled sources determine how long a run takes and how much load it creates. Start conservative, measure, and adjust one setting at a time. More sources and higher concurrency increase coverage but also noise and the risk of rate limiting. A well-tuned configuration completes reliably within the window you have and leaves headroom on the system.

## Automation and reproducibility

A configuration file is the foundation of reproducible automation. A scheduled job can reference a fixed configuration, guaranteeing that each run uses the same scope and sources. Store the configuration alongside the output with a timestamp, so any result can be traced to the exact settings that produced it. This is essential for professional reporting and is expanded in [[Automation-Amass]].

## Limitations

Configuration cannot fix a fundamentally incomplete source set or make an out-of-scope target safe to test. It cannot guarantee that a provider remains available or that a key stays valid. Version drift can silently change behavior, so configuration must be reviewed when the tool is upgraded. Documentation in the file itself, using YAML comments, helps future readers understand why a setting exists.

## Summary

Amass configuration turns a collection of flags into a documented, repeatable run definition. It governs scope, timing, resolvers, data sources, credentials, and output, with precedence rules that decide which setting wins. Because the format changed between major versions, always match the file to your installed version and verify settings with verbose output. Keep scope precise, protect secrets, maintain separate passive and active profiles, and store the configuration with the results so every finding can be traced to the settings that produced it.

## Worked example: building two profiles for one engagement

A common professional pattern is to maintain separate configuration profiles for the quiet and active phases of the same engagement. This example builds both for an authorized domain and shows how to test them safely.

Start by creating a dedicated directory with restrictive permissions:

```bash
mkdir -p ~/engagements/lab-example
chmod 0700 ~/engagements/lab-example
```

The passive profile includes only sources that read third-party data and sets a small query cap. It might look like this, with keys and source names adapted to your version:

```yaml
scope:
  domains:
    - lab.example
  excluded:
    - partner.example.net
options:
  max_dns_queries: 0
datasources:
  api_keys:
    provider_one: "REPLACE_WITH_YOUR_KEY"
```

In this illustrative profile, the scope lists the authorized root and excludes a partner domain discovered through a shared certificate. Setting the DNS query cap to zero represents a passive-only intent in this example; confirm how your version interprets that value, because some releases use a different mechanism to disable active work. The placeholder key must be replaced with a legitimate one or the entry removed.

The active profile keeps the same scope but sets real resolver and timing options:

```yaml
scope:
  domains:
    - lab.example
  excluded:
    - partner.example.net
options:
  max_dns_queries: 500
  timeout: 20
```

Both profiles share the same exclusion, which is the point: the authorization decision is made once and applied everywhere. Test each profile with a short run:

```bash
amass enum -config ~/engagements/lab-example/passive.yaml -d lab.example -v -o /tmp/passive-test.txt
amass enum -config ~/engagements/lab-example/active.yaml -d lab.example -v -o /tmp/active-test.txt
```

Purpose: verify that each profile behaves as intended before a long run. The verbose flag shows which sources run and whether the scope rules are applied. Expected output: a small file for each run with progress information on standard error. Common errors: ignored keys because of version mismatch, a misspelled exclusion, or an unreadable key. Verification: confirm the partner domain never appears in either output file. Security note: keep the configuration directory private because it holds credentials.

Store both files with the engagement output. A future reader can then see exactly which rules produced a result, which is what makes the work reproducible.

## Configuration as a safety control

It is worth stating plainly that scope rules in configuration are a procedural safety control, not a technical barrier. A determined user can override them with a flag or a different file. Their value comes from making the authorized boundary explicit and from being included in review and automation. Treat changes to the scope section as significant events that require a second look, especially in a team environment.

Secrets in configuration are a second concern. A file that contains keys should never be shared, committed, or displayed in a screenshot. Use placeholders in teaching material, restrict permissions, and rotate a key if it may have been exposed. If your version supports environment variables for secrets, prefer that mechanism where your organization approves it.

## Common mistakes and misconceptions

One misconception is that a setting written in the file always takes effect. Unknown keys are commonly ignored, so a typo produces silent failure. Confirm with verbose output.

Another mistake is using one configuration for every engagement and editing it in place. This makes it impossible to reproduce older results and risks leaving a previous client's domain in scope. Give each engagement its own directory.

A third mistake is assuming passive mode is guaranteed by a flag alone. If a source plugin performs a direct lookup, check the documentation and verbose output to understand what actually happens. The flag is a strong signal of intent, not a substitute for understanding your sources.

## Knowledge check

1. Which settings usually take precedence, command-line flags or the configuration file? Answer: command-line flags normally override the file.
2. Why keep separate passive and active profiles? Answer: to make the authorization phase explicit and reduce the chance of accidental active testing.
3. What does a blacklist or exclusion do? Answer: removes a name even if a source reports it.
4. Why must keys be excluded from shared files? Answer: they identify an account, may be billed, and can be abused if leaked.
5. How do you confirm a setting took effect? Answer: run with verbose output and read the effective configuration.

## References

- [Amass Documentation](https://owasp-amass.github.io/docs/) — OWASP Amass contributors, current. Accessed 2026-11-25.
- [Amass Source Repository](https://github.com/owasp-amass/amass) — OWASP Amass contributors, version 5.1.3, 2026-10-25. Accessed 2026-11-25.
- [YAML 1.2 Specification](https://yaml.org/spec/1.2.2/) — YAML specification authors, current. Accessed 2026-11-25.
- [OWASP Amass GitHub Wiki](https://github.com/owasp-amass/amass/wiki) — OWASP Amass contributors, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Network Information (T1590)](https://attack.mitre.org/techniques/T1590/) — MITRE, current. Accessed 2026-11-25.
