---
title: Sherlock if Maintained
aliases:
  - Sherlock Username Search
tags:
  - osint
  - tools
  - usernames
  - maintained-check
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Sherlock if Maintained

> [!info]+ Key idea
>
> Sherlock checks a username across many public social sites. It is maintained at the time of writing. Use it only with synthetic usernames or accounts you own. A name match is an indicator, not proof of identity.

This note records the maintenance check and the documented commands. The filename keeps the qualifier from the learning plan. Always re-check the project before relying on it.

## Purpose and Use Cases

### What the tool does

Sherlock is a command-line tool that searches for a username across more than 400 social networks and other sites. It reports sites where the name appears and can write results to files.

The tool answers a narrow question: does this exact name appear on a public profile? It does not confirm that two profiles belong to the same person. It does not collect private data. It does not bypass login controls.

### Safe use cases

- Test a synthetic username created for a lab.
- Check a username tied to a public project account you own.
- Learn how username enumeration works in a controlled way.

> [!warning]+ Boundary
>
> Do not search for private individuals. Do not use results to build a profile of a person. Do not impersonate anyone. Do not collect personal details from discovered profiles. A username match is an indicator, not proof of identity or conduct. See `[[Username-Reuse]]` and `[[Ethical-Boundaries-Social]]`.

### Maintenance check

At the time of writing, the official repository showed recent activity, version 0.16.0 in the help output, and a warning that some third-party packages for ParrotOS and Ubuntu 24.04 appear broken. The README recommends `pipx`, `pip`, `uv`, or Docker. This is a maintained tool. Record the check date and repeat it before a course or engagement. See `[[Tool-Maintenance-Status]]`.

## Features

- Search one username or several usernames in one run.
- Search more than 400 sites from a maintained site list.
- Filter to named sites with `--site`.
- Export to text, CSV, XLSX, or JSON.
- Control timeouts and output location.
- Limit checks to a local data file with `--local`.
- Print all sites or only found sites.

## Architecture and Working Method

### Site list and requests

Sherlock reads a data file containing site definitions. For each site, it constructs a URL from the username and performs a request. It then interprets the response to decide whether the profile exists. Site definitions change often because sites change their URLs and responses.

```mermaid
flowchart TD
  A["Operator supplies a synthetic username"] --> B["Load site definitions"]
  B --> C["Build one request per site"]
  C --> D["Interpret responses"]
  D --> E["Report found or not found"]
  E --> F["Write output file if requested"]
```

The interpretation step is a source of false results. A site may return the same status for an existing and a missing profile. A site may block automated requests. A changed template may produce a false positive.

### Result meaning

A reported profile means the tool's rule matched a public response. It does not mean the profile belongs to the person the researcher has in mind. Shared names are common. [[Username-Reuse]] explains why a match is weak on its own.

## Installation and Dependencies

### Documented installation

The README gives several methods. The recommended one for a clean setup is `pipx`:

```bash
pipx install sherlock-project
```

`pip` or `uv` may be used instead. Docker is also documented:

```bash
docker run -it --rm sherlock/sherlock
```

`pipx` installs the tool in an isolated environment. `docker run` uses a container and removes it after the session. Expected output of a successful install is a working `sherlock` command.

The README warns that some community packages for ParrotOS and Ubuntu 24.04 appear broken. Prefer `pipx`, `pip`, `uv`, or Docker on those systems.

### Verify the tool

```bash
sherlock --help
sherlock --version
```

Expected output is the current option list and version. Record the version.

### Dependencies

- Python with `pipx`, `pip`, or `uv`.
- Network access to the public sites.
- Optional Docker.

## Basic Usage

Use a synthetic username that you created for the lab:

```bash
sherlock lab_user_2026
```

Expected output lists sites where that name was found, or a message that nothing was found. For several names:

```bash
sherlock lab_user_2026 lab_alt_2026
```

Accounts found are stored in an individual text file with the matching username, as documented in the README. Check the working directory for new files.

## Commands and Options

The following options appear in the README's help output for version 0.16.0. Confirm them with `sherlock --help` in the installed version.

| Option | Purpose |
|---|---|
| `USERNAMES` | One or more usernames to check. |
| `--version` | Show version information. |
| `--verbose`, `-v`, `-d` | Show debug information. |
| `--folderoutput FOLDEROUTPUT` | Save multiple results in a folder. |
| `--output OUTPUT` | Save a single result to a file. |
| `--csv` | Create a CSV file. |
| `--xlsx` | Create an Excel file. |
| `--site SITE_NAME` | Limit the search to named sites. |
| `--json JSON_FILE` | Load data from a JSON file. |
| `--timeout TIMEOUT` | Set the response wait time in seconds. |
| `--print-all` | Show sites where the name was not found. |
| `--print-found` | Show sites where the name was found. |
| `--no-color` | Disable colour output. |
| `--browse` | Open results in the browser. |
| `--local` | Use the local data file. |
| `--nsfw` | Include sites marked as not safe for work. |
| `--txt` | Enable text file output. |
| `--ignore-exclusions` | Ignore upstream exclusions; more false positives. |

Avoid `--browse` in a research profile unless the results are owned. Avoid `--nsfw` in a lab. `--ignore-exclusions` deliberately increases false positives and should not be used for routine work.

## Output Interpretation

### Found results

A "found" result is a lead. Open the page only if it is public and relevant to a lawful question. Do not capture personal details. Record the site name, the exact address, and the time.

### Not found results

"Not found" is weaker than absence. The site may have changed its response. The request may have timed out. Treat this as a coverage gap.

### Output files

Text, CSV, XLSX, and JSON files can contain profile addresses. Store them with restricted access. Delete them at the end of the lab. Do not commit them to a repository.

## Recommended Workflow

1. Create a synthetic username for the lab.
2. Verify the installed version and record it.
3. Run a bounded search with `--site` against a small number of sites first.
4. Record found and not-found results with a time.
5. Check a second tool or manual search before treating a result as a lead.
6. Delete output files when the lab ends.
7. Re-check maintenance status before the next use.

## Limitations

- False positives occur when a site returns the same response for all names.
- False negatives occur when a site blocks requests or changes layout.
- The site list changes over time.
- Results identify public profile names, not people.
- Some sites are excluded by default; overriding exclusions increases noise.
- Third-party packages can be broken even when the project is active.
- Bulk or repeated use can violate site terms.

## Privacy, Legal and Ethical Notes

Search synthetic usernames or accounts you own. Do not search for private individuals. Do not open or record private data from discovered profiles. Do not impersonate a profile owner. Respect site terms and rate limits. Use a research profile that is separate from personal accounts. [[Privacy-Protection-OSINT]] and [[Platform-Terms-and-Privacy]] give the broader rules.

## Common Mistakes

- Treating a name match as identity proof.
- Using a real person's username for practice.
- Ignoring false positives from site template changes.
- Using broken community packages without checking the warning.
- Keeping output files with personal data.
- Running broad searches without a question.

## Background on Username Enumeration

Username reuse is common because people want the same name across services. A tool that checks a name across many public sites can reveal where that name is used. That capability is useful for a defensive self-check on a project account. It is risky when aimed at a private person. A name match never proves that two accounts belong to the same human being.

Sherlock works by requesting public profile URLs built from a site list. It interprets the response using rules in that list. Sites change their URLs and responses often. The maintained project updates the list, but individual sites can still break. This is why a result must be read as a tool observation with a date. [[Username-Reuse]] explains why a match is weak evidence. [[Public-Account-Discovery]] covers the wider topic.

## Worked Lab with a Synthetic Username

Objective: test a synthetic username you created for the lab.

1. Create a unique username for a test account you own, or choose a clearly synthetic string with no real owner.
2. Verify the tool version with `sherlock --version`.
3. Run `sherlock <synthetic-name>` with a small site list if possible.
4. Record found and not-found results with a time.
5. Open only public pages that belong to your own test account.
6. Mark any result that looks like a false positive.
7. Delete the output file when the lab ends.
8. Re-check the project maintenance status and record the date.

Expected output is a short list of results and a maintenance note. No captured output is included here because a real run depends on a live site list. Do not use a real person's name for practice.

## False Positive Analysis

A false positive occurs when the tool reports a profile that does not correspond to the name. This happens when a site returns the same page for every request, when a profile has been deleted but the site still responds, or when a layout change breaks the rule. A false negative occurs when the tool misses a real profile because the site blocks requests or changes its URL.

Record both types. If a reported page is unrelated, write the reason and do not count it. If a known owned profile is missed, note that the site rule may be stale. A single run is not a complete census of a username. [[Confidence-Levels]] explains how to state this uncertainty.

## Tool Comparison

| Tool | Main target | Current status at writing |
|---|---|---|
| Sherlock | Usernames across public sites | Active, verify site list |
| theHarvester | Domains, emails, hosts | Active |
| SpiderFoot | Broad automated collection | Active |

The tools are not substitutes. Sherlock checks names. `[[theHarvester]]` checks domains. `[[SpiderFoot]]` automates many sources. Use each for the question it answers. [[Tool-Maintenance-Status]] gives the check method.

## Self-Check Questions

1. What version did you record?
2. Which username did you use and why was it safe?
3. Which results did you mark as false positives?
4. How did you treat a not-found result?
5. Why did you avoid opening unrelated profiles?
6. What did you delete at cleanup?
7. When will you re-check maintenance?


## Additional Notes and Practice

A username is not an identifier. Many people use the same name. A service can allow duplicate names with different numeric identifiers. A name that appears on five sites may belong to five different people. Write the result as "the name appears on this site" rather than "this person has an account here". This language is a small change with a large effect on accuracy.

The site list is the tool's model of the web. It can contain sites that changed their URL scheme. It can omit new sites. Exclusions are applied for a reason, often because a site produces misleading responses. Overriding exclusions increases false positives. Use the default list for routine work and write a note when a filter was changed. [[False-Positives-Dorking]] in Module 2 explains false positives in a related context; use path text for that module.

A research profile should not contain personal accounts. The tool may open results in a browser when requested. Avoid that option unless the result belongs to an owned test account. Keep output files in a lab folder and delete them at the end. A file with a list of public profiles is still collected data.

Practice task: run the tool on a synthetic name and on a name tied to an account you own. Compare the result lists. Write one paragraph about false positives and one about false negatives. Record the version and the check date for maintenance. [[Tool-Maintenance-Status]] gives the record format.


## Closing Practice Notes

A username result is a statement about a public name. It is not a statement about a person. Many users share names. Sites allow duplicates and change their response rules. Write "the name appears on this site" and stop. [[Username-Reuse]] explains why a match is weak evidence. [[Account-Enumeration-Risks]] explains the wider risk.

The site list is the tool's model of the web. It can be stale. Exclusions exist because some sites produce misleading responses. Overriding them increases noise. Use the default list for routine work and record any change. [[Tool-Maintenance-Status]] explains the maintenance check.

Output files contain profile addresses. Keep them in a lab folder and delete them at cleanup. Use a research profile that has no personal accounts. Avoid the browse option unless the result belongs to an owned test account. [[Privacy-Protection-OSINT]] gives the boundary.

| Result | Safe interpretation |
|---|---|
| Found | The name matched a public response |
| Not found | No match in this run |
| False positive | Site rule produced a misleading match |
| Error | Site or request failed |

Practice task: run the tool on a synthetic name and on a name you own. Write one paragraph on false positives and one on false negatives. Record the version and check date.


A final reminder about wording: write that a name matched a site's public response. Do not write that a person was found. The difference is small in a terminal and large in a report. [[Public-Account-Discovery]] explains why a public profile match is only a starting point and never a conclusion about a person.


## Key Takeaways

1. Sherlock is a maintained username search tool at the time of writing.
2. It checks public names across hundreds of sites.
3. A match is an indicator, not identity proof.
4. Use synthetic usernames and a research profile.
5. Verify version, site list, and maintenance status before use.

## References

- [Sherlock repository](https://github.com/sherlock-project/sherlock) — Sherlock Project. Accessed 2026-11-27.
- [Sherlock project site](https://sherlockproject.xyz) — Sherlock Project. Accessed 2026-11-27.
- [SpiderFoot repository](https://github.com/smicallef/spiderfoot) — project maintainers. Accessed 2026-11-27.
- [RFC 3912 — WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
- [RFC 7484 — RDAP](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT project. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
