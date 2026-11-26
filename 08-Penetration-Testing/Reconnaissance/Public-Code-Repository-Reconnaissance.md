---
title: Public Code Repository Reconnaissance
aliases:
  - GitHub Recon
  - Public Repository OSINT
tags:
  - penetration-testing
  - reconnaissance
  - osint
  - code
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: intermediate
---

# Public Code Repository Reconnaissance

> [!info]+ Key idea
>
> Public code repositories expose configuration files, documentation, and accidental secrets. A tester searches an owned or authorized organisation's public repositories for hostnames and technology clues, then verifies every lead.

> [!warning]+ Authorization boundary
>
> Search only public repositories that belong to the in-scope organisation or that the tester owns. Do not use any credential, token, or key found in public code. Report exposure through the agreed channel and follow the data handling rules.

---

## 1. Fundamentals

A public code repository is a storage service for source code that anyone can read. Developers use these services to publish open source projects and to collaborate. Organisations also use them for internal projects that are accidentally public. A repository holds files, commit history, branches, tags, and metadata such as organisation names and contributor profiles.

Public code repository reconnaissance means searching that public data for facts about an in-scope target. The useful facts include hostnames, domains, IP address ranges, technology names, configuration values, and documentation paths. A tester can also find evidence of internal naming conventions, which helps subdomain discovery.

Why does this matter? Developers often paste real configuration into example files. A script may contain a hostname that never appears on the public website. A deployment file may name a cloud region or a storage bucket. A README may describe an internal tool. These details expand the tester's picture without a single packet to the target.

The technique is passive with respect to the client. The repository host sees the query. The target does not. A tester still follows the platform terms and uses a dedicated assessment account. Bulk cloning of public repositories may breach terms and is unnecessary for most tests.

A key rule governs this note. A secret found in public code is reported as an exposure. It is never used. Using a credential to access a system would cross the authorization boundary and could harm the client. The tester records the file path, the repository, the type of secret, and the date. The tester does not copy the secret value into a report.

The output of repository reconnaissance is a lead list. Each hostname or technology name is verified through DNS or a public page before it becomes an asset. [[Subdomain-Discovery]] explains verification. [[Reconnaissance-Data-Correlation]] explains how repository evidence joins other sources.

---

## 2. Core theory

Repository data has a structure that shapes the search.

1. An organisation account holds many repositories.
2. A repository holds a tree of files at each commit.
3. A commit records a change with a message, an author, and a timestamp.
4. A branch is a named line of development.
5. A tag marks a release.
6. An issue and a pull request hold discussion text.

Every part can contain a lead. A commit message may mention a service name. An issue may contain a stack trace with an internal path. A pull request may describe a migration. A tester searches across these surfaces where the platform allows it.

File types have different value. Configuration files may hold endpoints. Documentation files may hold architecture descriptions. Dependency manifests list libraries and versions. Scripts may hold hostnames. Test fixtures may hold example data that mirrors production. A tester focuses on file types that are likely to hold configuration and then expands based on what is found.

Search methods vary. A platform's own search can restrict results to an organisation. A general search engine can index repository files. A tester can also clone a small repository into a lab and search locally. Cloning is read-only and stays inside the lab. A tester does not clone large volumes of data.

History matters as much as current files. A secret may have been removed from the current tree but remain in an old commit. A hostname may appear only in a past version. A tester can inspect commit history for the in-scope organisation. Any finding from history is labelled with the commit date.

False positives are common. Example domains such as `example.com` are placeholders. Library test files contain fake hostnames. A tester checks whether a string belongs to the in-scope suffix before recording it. A generic technology name in a dependency file does not prove that the technology is deployed in production.

```mermaid
flowchart TD
  A["In-scope organisation"] --> B["Repository list"]
  B --> C["Current files"]
  B --> D["Commit history"]
  B --> E["Issues and discussions"]
  C --> F["Candidate strings"]
  D --> F
  E --> F
  F --> G["Filter placeholders"]
  G --> H["Verify hostnames with DNS"]
  H --> I["Verified leads"]
```

The diagram shows three surfaces feeding one candidate list. Filtering removes placeholders. DNS verification turns a string into an asset or a lead.

Automated scanning of public repositories can find exposure at scale. A tester uses a small, authorized scope and respects rate limits. A platform API is preferred over scraping. A tester records the query and the result count. A sudden large result set is reviewed manually rather than pasted into a report.

---

## 3. Technical internals

A git repository stores objects by content hash. A commit object points to a tree object. A tree points to blobs and other trees. A blob holds file contents. This structure means an old version of a file remains retrievable as long as its object exists. Deleting a file from the current branch does not remove it from history.

A tester reading history looks at the commit timestamp and the file diff. The diff shows added and removed lines. A hostname added in one commit and removed in another still exists in the object store. The tester records the commit identifier and the date. Those two fields let another person retrieve the same evidence.

A file path can be informative. A path such as `config/production.yml` suggests a production configuration. A path such as `tests/fixtures/` suggests test data. A tester treats both as leads. Production-looking paths carry more weight, but a developer may copy a production file into a test folder. Verification is still required.

Secret formats have recognisable shapes. An application programming interface token may be a long string with a prefix. A private key begins with a fixed header line. A database connection string includes a scheme and a host. A tester recognises the category without copying the value. The report states the category and the file path.

Environment variables are a common pattern. A configuration file may reference a variable name instead of a value. The variable name itself reveals the service. A tester records names such as a mail host variable or a storage endpoint variable. A tester does not guess the value.

Webhooks and continuous integration files may reveal deployment targets. A workflow file may contain a domain used for deployment. A tester records the domain as a lead. A deployment domain may be internal and may not resolve publicly.

Platform metadata matters. An organisation name may reveal a product line. A contributor profile may list a company. A repository description may name a service. A tester records public metadata only. A tester does not profile individuals or collect personal data beyond what the engagement needs.

```mermaid
flowchart TD
  A["File blob"] --> B["Identify file type"]
  B --> C["Extract strings"]
  C --> D["Classify string"]
  D -->|Hostname| E["DNS verification"]
  D -->|Secret| F["Report exposure"]
  D -->|Technology| G["Verify with other source"]
  E --> H["Evidence table"]
  F --> H
  G --> H
```

The diagram shows classification after extraction. Different string types follow different paths. A secret is reported, never used.

---

## 4. Practical implementation

Use repositories you own or that belong to the authorized target. The workflow finds leads without touching the client's infrastructure.

1. Write the in-scope organisation names and domain suffixes.
2. Search the platform for repositories under those names.
3. Search for the domain suffix inside repository files.
4. Inspect configuration and documentation files that match.
5. Inspect commit history for the same suffix.
6. Classify each string as hostname, technology, secret category, or placeholder.
7. Verify hostnames with DNS and store raw evidence.

```bash
# Clone a small repository you own into a lab directory.
git clone https://example.invalid/lab-org/lab-config.git

# Search the working tree for the owned domain suffix.
grep -R -n "lab.example.test" lab-config/

# Verify a discovered hostname.
dig dev.lab.example.test A +noall +answer
```

The first command clones a repository that the tester controls. The placeholder host in the Uniform Resource Locator is not a real target. The second command searches the local copy. The third verifies a name with DNS. All steps stay inside the lab.

Expected output from the search is a set of file paths and line numbers. Expected output from the DNS query is an answer or a negative status. A tester records the file path beside each finding. A tester does not paste secret values into the evidence table.

Interpretation follows classification. A hostname under the in-scope suffix is a lead to verify. A placeholder domain is discarded. A secret category is an exposure to report. A technology name is a hint to verify with a header or a certificate.

Common errors include searching a suffix that is too broad, confusing a library test host with a real host, and reading a stale commit as current. Record the commit date. Repeat a DNS query when a result is negative, since a name may have been removed recently.

Limitations include private repositories, deleted repositories, and internal code hosts. A tester states that only public data was reviewed. A negative search does not prove that no exposure exists.

Defensive relevance is strong. An organisation can scan its own public repositories for domain strings and secret patterns. It can remove secrets, rotate exposed credentials, and make private repositories private. It can add pre-commit checks that block common secret formats.

---

## 5. Advanced practice

Enterprise repository reconnaissance is part of asset discovery and exposure management. The team keeps a list of approved public repositories. Any repository outside the list is reviewed. The review checks whether it belongs to the organisation and whether it contains in-scope strings. A tester reports unknown repositories through the agreed channel.

Secret exposure handling has a strict sequence. The tester records the repository path, the file path, the commit identifier, and the category. The tester does not copy the value. The tester alerts the client through the agreed channel. The client rotates the credential. The tester records that the exposure was reported. A tester never validates a secret by using it.

Historical analysis often produces the best findings. A tester sorts commits by date and searches the diffs. A domain that appears only in old commits may represent a retired environment. A domain that appears recently may represent a new service. The timeline helps the client understand which exposures are still relevant.

Correlation links repository findings to other sources. A hostname in a deployment file plus a certificate log entry plus a DNS answer is strong. A hostname in a test fixture alone is weak. [[Reconnaissance-Data-Correlation]] explains the scoring. A tester records which sources agree.

Automation respects platform limits. An official API can search a small organization. A script stores the query, the result count, and the raw metadata. [[Reconnaissance-Automation]] describes the design. A script must never attempt to authenticate with found credentials or to access private data.

Trade-offs involve scope and noise. Searching an entire organisation may return thousands of results. Restricting the search to a domain suffix is precise but may miss leads that use a different suffix. A tester starts with the exact suffix and expands with organization names. Each expansion is recorded.

> [!important]+ Secret rule
>
> Report a found secret by category and location. Never test it, replay it, or copy its value into a report. Rotation is the client's action.

---

## Guided lab exercise

The objective is to find and classify in-scope strings in a repository you own. Prerequisites are a small public or local repository, a search tool, and a DNS query tool. Store all raw results in a lab folder.

Follow these steps. First, create a small repository with a configuration file that contains the owned domain suffix. Second, add a commit that introduces an internal-looking hostname. Third, add a later commit that removes the line. Fourth, search the current tree for the suffix. Fifth, search the commit history for the suffix. Sixth, classify each match as live hostname, historical hostname, placeholder, or secret category. Seventh, verify each hostname with DNS. Eighth, write the evidence table with file path and commit identifier.

Expected observations include one match in the current tree, one match only in history, and possibly a placeholder string. The historical hostname may no longer resolve. A placeholder domain should be discarded. Each outcome is normal.

Interpretation stays narrow. State that history preserves removed lines. State that a placeholder is not an asset. State that a negative DNS answer makes a name a historical lead. Do not copy any test secret value into the report.

Cleanup is read-only for external systems. Delete the local clone when the exercise is complete. Keep the evidence table. Do not publish the test repository with real credentials.

## Depth checkpoints

At the fundamentals level, the reader should be able to explain why a public repository can reveal more than a website. At the core theory level, the reader should be able to name the repository surfaces that hold leads. At the internals level, the reader should be able to explain why a removed line remains in git history. At the practical level, the reader should be able to search an owned repository, classify strings, and verify hostnames. At the advanced level, the reader should be able to handle a secret exposure by reporting it without using it.

## Field reference

### What this note is for

public code repository reconnaissance supports one part of reconnaissance: find in-scope strings in public source repositories. The tester applies it to repositories owned by the target or the tester. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are current files, commit history, issues, and platform metadata. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, list in-scope organisation names and suffixes. Second, search repository files for the suffix. Third, inspect configuration and documentation files. Fourth, search commit history for the same suffix. Fifth, classify strings as hostname, technology, secret category, or placeholder. Sixth, verify hostnames with DNS. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a repository path, a file path, a commit identifier, and a string category. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. a placeholder domain is not an asset, a stale commit is not current, a rate limit truncates a search, and a secret value must never be copied. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. private repositories, deleted repositories, and internal code hosts. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. scan your own public repositories, rotate exposed credentials, and add secret checks to the pipeline. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does public code repository reconnaissance answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[Search-Engine-Reconnaissance]] and [[Subdomain-Discovery]].

## Common mistakes

- Using a credential found in public code.
- Reporting a placeholder domain as an asset.
- Ignoring commit history.
- Cloning large volumes of data without a need.
- Copying secret values into a client report.

## Defensive perspective

Scan your own public repositories for domain strings and secret patterns. Rotate exposed credentials immediately. Make internal projects private. Add secret scanning to the development pipeline. Review commit history when a repository becomes public. These controls reduce what an adversary can learn.

## References

- [Git documentation: Git Internals, Objects](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects) — Git project. Current documentation. Accessed 2026-11-26.
- [GitHub Docs: Searching code](https://docs.github.com/en/search-github/searching-on-github/searching-code) — GitHub. Current documentation. Accessed 2026-11-26.
- [ATT&CK Technique: Search Open Technical Databases](https://attack.mitre.org/techniques/T1593/006/) — MITRE ATT&CK. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
