---
title: Gobuster Wordlists
aliases:
  - Wordlists for Gobuster
  - Gobuster Wordlist Selection
tags:
  - gobuster
  - wordlists
  - seclists
  - enumeration
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Gobuster Wordlists

> [!info]+ Key idea
>
> A wordlist is the set of candidate names Gobuster tests, and its quality matters more than thread count. Choosing a list that matches the target technology and the enumeration mode gives better results than a larger generic list, while a poor list cannot find names it does not contain.

## Introduction and purpose

Gobuster does not guess intelligently. It tries exactly the strings you give it. A directory scan with a list of ten words can only find those ten paths. A DNS scan with a list lacking `dev` will never find a development subdomain. This makes wordlist selection the most consequential decision in a scan.

The purpose of this note is to explain where wordlists come from, how they are structured, how to choose one for each mode, and how to build a small custom list for a lab. It also covers pitfalls such as comment lines, duplicates, encoding, and size.

## Sources of wordlists

The two most common public collections are SecLists and FuzzDB.

SecLists, maintained by Daniel Miessler and contributors, is a large curated repository organised by discovery type. Relevant directories include `Discovery/Web-Content/` for paths and files, `Discovery/DNS/` for subdomain names, and `Passwords/` for credential lists used in controlled lab fuzzing. The repository is available at https://github.com/danielmiessler/SecLists.

FuzzDB, at https://github.com/fuzzdb-project/fuzzdb, provides attack patterns and discovery lists with a different organisation. Both projects are community maintained; verify the content before use and never use lists containing real credentials or personal data in a way that violates the lab rules.

Kali Linux ships some wordlists under `/usr/share/wordlists/`, including the `dirb` lists and, if installed, a copy of SecLists under `/usr/share/seclists/`. Ubuntu 24.04 does not include these by default. Check what is present:

```bash
ls -la /usr/share/wordlists
ls -la /usr/share/seclists/Discovery/Web-Content
```

Install SecLists on a Debian-family system from the repository:

```bash
sudo apt update
sudo apt install seclists
```

If the package is unavailable, clone the repository into a lab directory:

```bash
git clone --depth 1 https://github.com/danielmiessler/SecLists.git ~/SecLists
```

Use the cloned path in the `-w` option.

## Structure of a wordlist

A wordlist is a plain text file, normally one candidate per line. Directory mode treats each line as a path component, DNS mode as a name to append to the domain, and vhost mode as a name to append or use directly. Blank lines are skipped.

Version 3.7 changed comment handling: strings beginning with `#` are no longer ignored. A list with comment headers will generate requests for those lines. Check the first lines of any list before use:

```bash
head -n 10 /usr/share/seclists/Discovery/Web-Content/common.txt
wc -l /usr/share/seclists/Discovery/Web-Content/common.txt
```

`wc -l` reports the number of lines, which is a good estimate of request count before extensions multiply it.

Character encoding matters. A file with Windows line endings may produce candidates with a trailing carriage return, which will not match anything. Normalise a list in the lab:

```bash
sed 's/\r$//' dirty.txt > clean.txt
```

This removes a trailing carriage return from each line. Use a copy so the original list is unchanged.

Duplicates waste requests. Remove them while preserving order:

```bash
awk '!seen[$0]++' wordlist.txt > wordlist_unique.txt
```

The awk expression prints a line only the first time it appears. Check the counts before and after to confirm.

## Choosing a list by mode

Directory mode needs path names. Start with `common.txt` for a quick baseline, then use `directory-list-2.3-medium.txt` for broader coverage. Technology-specific lists such as `PHP.fuzz.txt` or API endpoint lists produce better results than a generic list when the server technology is known from [[HTTP-Enumeration]].

DNS mode needs subdomain names. SecLists `Discovery/DNS/subdomains-top1million-5000.txt` is a common starting point, with larger variants available. Short lists are useful for a first pass because wildcard detection and resolver behaviour can be checked quickly.

Virtual host mode uses the same name lists as DNS mode. The quality of host-name guesses matters more than quantity; names such as `dev`, `staging`, `admin`, and `git` are frequent in lab configurations.

Fuzz mode needs values appropriate to the substituted position. For parameter names, use a web-content list. For values in a controlled login test, use a small list of dummy values you created in the lab, never a real credential database. See [[Fuzzing-Fundamentals]].

S3 and GCS modes need candidate bucket names, often derived from company or brand words. These modes are out of scope for the local lab workflow in this domain and are mentioned only for completeness.

## Custom lists for the lab

A small custom list is often more useful than a large public one because you control the target. Create one with a here-document:

```bash
cat > lab_paths.txt <<'EOF'
admin
login
dashboard
uploads
backup
config.php
robots.txt
index.html
EOF
```

Purpose: enumerate known paths in your intentionally vulnerable local application. This list is illustrative; replace the entries with paths relevant to your lab.

Generate combinations from several words without installing extra tools:

```bash
for prefix in dev staging admin; do
  for name in api panel git; do
    printf '%s-%s\n' "$prefix" "$name"
  done
done > lab_hosts.txt
```

The nested loops emit names such as `dev-api` and `staging-git`. Feed the file to vhost or DNS mode. Such generated lists are useful in a lab where you know the naming convention.

Prepend words to a list using shell tools:

```bash
sed 's|^|/|' names.txt > leading_slash.txt
```

This adds a leading slash to each line. Gobuster normally builds paths itself, so leading slashes are usually unnecessary; only use this when a fuzz template requires it.

## Wordlist size and performance

Request count is approximately the number of lines times one plus the number of extensions. A 20,000-line list with three extensions produces about 80,000 requests. At ten concurrent workers and a fast local server, this is manageable; across a slow or rate-limited service it is not.

Estimate before running:

```bash
wc -l wordlist.txt
```

Combine with thread and timeout settings from [[Threads]] and [[Timeouts]]. A two-pass strategy with a small list followed by a targeted list is usually faster and clearer than one huge run. [[Gobuster-Architecture]] explains why request count grows linearly with wordlist size.

## Security analysis and authorized use

Wordlists themselves are not attacks, but the requests they drive are. A large list against a public site is a brute-force attack and may be unlawful. Using real password databases in fuzz mode risks exposing real credentials in logs and is prohibited in this vault.

> [!warning]+ Authorized use only
>
> Use wordlists only against local VMs, intentionally vulnerable local applications, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never enumerate public domains or websites you do not own. Use dummy credentials and synthetic values; never load real credential databases into a fuzz run.

> [!tip+] Record the wordlist path and hash
>
> Save the exact wordlist path and a hash with every scan result. A result is not reproducible without knowing which list produced it. Use `sha256sum wordlist.txt` and store the value beside the output.

## Advanced: filtering, patterns, and integration

Gobuster's offset option skips a number of lines, which supports resuming a long scan or splitting a list across runs. Patterns apply a template containing `{GOBUSTER}` to each word, effectively generating a derived wordlist at run time. This multiplies requests and must be estimated carefully.

A Python script can merge several lists, normalise encoding, remove duplicates, and write a combined list. Use the standard library only:

```python
from pathlib import Path

seen = set()
out = []
for name in ["common.txt", "tech.txt"]:
    for line in Path(name).read_text(encoding="utf-8", errors="replace").splitlines():
        word = line.strip()
        if word and not word.startswith("#") and word not in seen:
            seen.add(word)
            out.append(word)
Path("combined.txt").write_text("\n".join(out) + "\n", encoding="utf-8")
```

The script reads two files, strips whitespace, skips blank lines and comments, removes duplicates while preserving order, and writes one combined file. It is an educational helper for lab lists, not a production tool.

Integration with detection engineering is practical. A blue team can record which wordlists an authorized scan used, then check whether log alerts fired for the resulting request pattern. Because wordlists are predictable, a defender can also build canary paths that appear in common lists and alert when they are requested.

## Common mistakes and misconceptions

Believing that the largest list is best is wrong; a targeted list often finds more relevant results in less time. Forgetting that comments are no longer skipped produces junk candidates. Using a list with Windows line endings produces candidates that never match. Assuming a wordlist miss proves absence is wrong; it only means that word was not tested. Using a real password list in a lab fuzz run violates the lab rules.

## Summary

Wordlists determine what Gobuster can find. SecLists and FuzzDB are the main community sources, and Kali ships a subset under `/usr/share/wordlists/`. Lists are plain text, one candidate per line, and version 3.7 no longer ignores comment lines. Choose by mode and target technology, normalise encoding, remove duplicates, and estimate request count before running. Custom lists are valuable in a controlled lab. Record the wordlist path and hash with every result, and keep all enumeration in authorized scope. Continue with [[HTTP-Status-Codes]].

## Wordlists by discovery phase

Different phases need different data. Host discovery uses lists of host names. Directory enumeration uses path and file names. Virtual host discovery uses name components. Parameter fuzzing uses names or values appropriate to the substituted position. Bucket enumeration uses brand-like names. Reusing one list across all phases wastes requests because most entries will not fit.

SecLists reflects this with separate directories. `Discovery/DNS/` holds subdomain lists, `Discovery/Web-Content/` holds path and file lists, and `Passwords/` holds credential lists for controlled lab exercises. FuzzDB organises data differently but serves the same purpose. Choosing the right collection is the first step in list selection.

A two-pass strategy works well. A small common list gives a fast baseline and reveals the target's error behaviour. A larger technology-specific list then adds depth. This is usually faster overall than debugging a huge first run that returns thousands of false positives.

## Validating and cleaning a list

Check a list before using it:

```bash
head -n 5 wordlist.txt
wc -l wordlist.txt
file wordlist.txt
```

`head` shows the first lines, `wc -l` counts entries, and `file` identifies the encoding. A UTF-8 list with non-ASCII characters may produce candidates that the web server interprets differently; in a lab, prefer simple ASCII tokens unless the target requires otherwise.

Version 3.7 no longer ignores lines starting with `#`. A list with comment headers will generate requests for those lines. Remove comments explicitly:

```bash
grep -v '^#' wordlist.txt > cleaned.txt
```

This removes lines beginning with a hash and writes the result to a new file. Keep the original list unchanged so the metadata can reference it.

Remove carriage returns with `sed 's/\r$//'` and duplicates with `awk '!seen[$0]++'`. Record the cleaning steps in the evidence because a cleaned list is a different input from the original. Hash both if the distinction matters.

## Building custom lists in the lab

Custom lists are powerful because you control the target. Generate combinations with shell loops, as shown earlier, or derive names from observed patterns. If the lab application uses routes like `/api/v1/users`, a list containing `api`, `v1`, `users`, and their combinations will find more than a generic list.

A short custom list also makes troubleshooting easier. With twenty words, a debug run is readable and every result can be explained. Once the behaviour is understood, a larger list can be used with confidence.

Never build lists from real personal data or leaked credential databases. In a lab, synthetic names and dummy values are sufficient and keep the work within the vault's ethical rules.

## Request-count estimation and list size

The number of requests is the number of entries multiplied by one plus the number of extensions for directory mode. DNS and vhost modes use the entry count directly. Compute it before running:

```bash
entries=$(wc -l < words.txt)
echo "$entries entries, with 3 extensions => $((entries * 4)) requests"
```

Purpose: print the expected volume so threads and timeouts can be chosen sensibly. A list of a million entries with three extensions produces four million requests, which is unreasonable for a small lab server. Split such a list with `--offset` or choose a smaller list.

## Storage and provenance

Store wordlists in a stable location and record the path in metadata. Hash the file so a later reader knows exactly which list was used:

```bash
sha256sum /usr/share/seclists/Discovery/Web-Content/common.txt
```

Lists change when repositories are updated, so a path alone is not a permanent identifier. A hash is. If a list was cleaned or generated, store a copy with the evidence rather than relying on the original path.

## Extended detection context

Wordlist choice shapes the request pattern. A generic list produces common paths and many 404 responses; a technology-specific list produces fewer requests and a higher hit rate. A defender can recognise both patterns. Planting a canary path that appears in a common list is a reliable way to detect directory brute force in a lab. Test the canary alert with a small scan.

## Common mistakes extended

Assuming the largest list is best is wrong. Forgetting that comments are no longer skipped adds junk. Ignoring Windows line endings produces candidates that never match. Treating a miss as proof of absence is wrong. Using a real password list in a lab fuzz run violates the rules. Failing to store the wordlist hash makes a result irreproducible.

## Evidence for list choices

The wordlist is an input to the scan, so its identity belongs in the evidence. Record the path, hash, line count, and any cleaning applied. A result found with a cleaned list should not be attributed to the original file, even if the cleaning removed only comments.

A manifest entry:

```text
wordlist: common.txt
path: /usr/share/seclists/Discovery/Web-Content/common.txt
sha256: <hash>
lines: 2207
cleaning: removed 4 comment lines and 3 duplicates
```

Purpose: make the exact input reproducible. Values are illustrative.

## Choosing between breadth and precision

A broad list covers more names but produces more noise and more requests. A precise list matches the target technology and produces clearer results. In a lab where you control the application, a precise custom list is usually better because you can verify every result. In an authorized engagement with unknown technology, a broad first pass followed by a precise second pass is the sensible order.

The decision also affects detection. A broad list produces a high request rate and many negative responses, which is easy to detect. A precise list is quieter. A defender should tune alerts for both patterns, which is another reason to test with several list sizes in the lab.

## Maintaining a lab list library

Keep a small directory of curated lab lists rather than relying on a single large file. Separate lists for paths, subdomains, extensions, and dummy fuzz values make each run clearer. Add a short note to each list describing the target it was built for. This is a small amount of organization that saves time in every later scan.

Version-control the library so changes are visible. When a list changes, note the date in the manifest of any scan that used it. [[Automation-Gobuster]] shows how to record the hash with automated runs.

## References

- [SecLists repository](https://github.com/danielmiessler/SecLists) — Daniel Miessler and contributors, current. Accessed 2026-11-25.
- [FuzzDB repository](https://github.com/fuzzdb-project/fuzzdb) — FuzzDB project, current. Accessed 2026-11-25.
- [Gobuster repository and README](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Gobuster changelog](https://github.com/OJ/gobuster/blob/master/README.md) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Kali Linux wordlists documentation](https://www.kali.org/tools/wordlists/) — Offensive Security, current. Accessed 2026-11-25.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
