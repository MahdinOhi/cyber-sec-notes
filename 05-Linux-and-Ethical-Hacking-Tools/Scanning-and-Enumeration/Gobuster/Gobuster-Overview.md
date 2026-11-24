---
title: Gobuster Overview
aliases:
  - Gobuster
  - Gobuster Tool Guide
tags:
  - gobuster
  - tool
  - enumeration
  - web
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Gobuster Overview

> [!info]+ Key idea
>
> Gobuster is a fast, Go-based brute-forcing tool that discovers hidden web directories, DNS subdomains, virtual hosts, cloud storage buckets, and arbitrary fuzz points by sending many requests from a wordlist and classifying the responses. It is the main content-discovery tool in this domain.

## Introduction and purpose

Gobuster answers one question repeatedly and quickly: "does this candidate name exist?" Given a base URL and a wordlist, it sends a request for each word and reports the ones whose responses look interesting. The same idea applies to DNS names, virtual host names, S3 and GCS bucket names, TFTP files, and generic fuzz positions.

The tool is written in Go, which gives it two useful properties: a single statically linked binary with no runtime dependencies, and efficient concurrency through goroutines. It was created by Jordan Drysdale, known as OJ, and is maintained as an open-source project on GitHub under the Apache 2.0 licence. Version 3 is the current major line; version 3.8 is a recent release in that line. Older tutorials written for version 2 use syntax that no longer works, so always check `gobuster version`.

The purpose in this domain is web and DNS content discovery during scanning and enumeration. [[HTTP-Enumeration]] describes what a web server reveals, and [[Directory-Enumeration]] explains the general technique. This note is the tool reference: installation, modes, options, workflows, output, troubleshooting, and limits. [[Gobuster-Architecture]] explains the internal request and response handling.

## Official project information

- Official website and source: the GitHub repository at https://github.com/OJ/gobuster.
- Documentation: the repository README and the output of `gobuster help [mode]`.
- Licence: Apache 2.0.
- Maintainer: Jordan Drysdale and community contributors.
- Current major version at the time of writing: 3.x, with 3.8 noted in the project changelog.

Always read the help text from the installed binary before relying on an option from a book or article, because the CLI library changed in version 3.7 and short option names were added. This note states where syntax differs across versions.

## Installation and dependencies

The recommended installation method uses the Go toolchain. Go 1.24 or newer is required for the latest release:

```bash
go install github.com/OJ/gobuster/v3@latest
```

The binary is placed in `$GOPATH/bin`, so that directory must be in `PATH`. Verify the installation:

```bash
gobuster version
```

Prebuilt binaries are published on the GitHub releases page. Download the archive for your platform, extract it, and place the executable in a directory on `PATH`. Verify the checksum if the release provides one.

Kali Linux includes Gobuster in its repositories:

```bash
sudo apt update
sudo apt install gobuster
gobuster version
```

The packaged version may lag behind upstream, so check the reported version and compare option names with the README. On Ubuntu 24.04 there is no default package; use the Go method or a release binary.

Docker is supported for isolated use:

```bash
docker run --rm -it ghcr.io/oj/gobuster:latest dir -u http://192.168.56.10 -w /usr/share/wordlists/dirb/common.txt
```

The target in that example is a local lab host. Never point the container at a public address.

Building from source:

```bash
git clone https://github.com/OJ/gobuster.git
cd gobuster
go mod tidy
go build
```

Wordlists are separate from the tool. SecLists and FuzzDB are common sources; see [[Wordlists]] for selection guidance.

## Modes

Gobuster uses a mode-based command structure introduced in version 3.0. The general form is:

```text
gobuster [mode] [options]
```

The modes are:

- `dir` sends HTTP requests for candidate paths. This is the default and most used mode.
- `dns` resolves candidate subdomains through a DNS resolver.
- `vhost` sends HTTP requests with candidate Host header values to find virtual hosts.
- `fuzz` replaces the `FUZZ` keyword in a URL, header, or body with each wordlist entry.
- `s3` enumerates public Amazon S3 bucket names.
- `gcs` enumerates Google Cloud Storage bucket names.
- `tftp` requests candidate file names from a TFTP server.

List the modes and their options:

```bash
gobuster help
gobuster help dir
gobuster dir --help
```

In version 2 the mode was selected with `-m`, which no longer exists. If a command fails with an unknown `-m` flag, the syntax is from an older version.

### Directory mode basics

```bash
gobuster dir -u http://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

The `-u` flag sets the base URL and `-w` the wordlist. Add extensions with `-x`:

```bash
gobuster dir -u http://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/common.txt -x php,txt,html
```

### DNS mode basics

Version 3.8 and later use `-do` for the domain. Earlier 3.x versions used `-d`:

```bash
gobuster dns -do lab.local -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -r 192.168.56.53:53
```

`-r` selects a resolver, which in a lab is your own name server. See [[DNS-Enumeration-Gobuster]].

### Virtual host mode basics

```bash
gobuster vhost -u http://192.168.56.10 -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain
```

`--append-domain` joins each word to the target domain. Without it, guesses are bare words and results are usually wrong. See [[Virtual-Host-Enumeration]].

### Fuzz mode basics

```bash
gobuster fuzz -u 'http://192.168.56.10/index.php?param=FUZZ' -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

The `FUZZ` marker is replaced by each wordlist entry. See [[Fuzzing-Fundamentals]].

## Important options across modes

- `-u` sets the target URL in HTTP-based modes.
- `-w` sets the wordlist path; `-` reads standard input.
- `-t` sets the number of concurrent workers, default 10.
- `-o` writes results to a file.
- `-q` enables quiet mode, suppressing banners and progress.
- `--no-progress` disables the progress display without suppressing results.
- `-k` skips TLS certificate verification. Use only for self-signed lab certificates.
- `--timeout` sets the request timeout as a duration such as `5s`.
- `--delay` adds a delay between requests, useful against rate limiting.
- `-a` sets a custom user agent.
- `-H` adds a header, and `-c` adds a cookie.
- `-m` in dir mode sets the HTTP method; note that in version 2 `-m` selected the mode.
- `-s` sets accepted status codes, and `-b` sets codes to exclude.
- `--exclude-length` filters responses by body size.

Check the exact spelling with `gobuster [mode] --help`, because short flags were expanded in version 3.7.

## Common workflows in the lab

A typical content-discovery workflow on an intentionally vulnerable local application proceeds as follows.

1. Confirm the target is reachable with curl.
2. Establish the error-page baseline with a random path.
3. Run a small common-path list first.
4. Add extensions and a larger list.
5. Verify every result with curl.
6. Save raw output and record the command and version.

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://192.168.56.10/
gobuster dir -u http://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/common.txt -t 10 -o lab_pass1.txt
gobuster dir -u http://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -x php,txt -t 20 --exclude-length 1245 -o lab_pass2.txt
```

Illustrative output from a directory run:

```text
===============================================================
Gobuster v3.x
===============================================================
[+] Url: http://192.168.56.10
[+] Threads: 20
[+] Wordlist: directory-list-2.3-medium.txt
---------------------------------------------------------------
/login                (Status: 200) [Size: 1523]
/admin                (Status: 403) [Size: 289]
---------------------------------------------------------------
```

This is illustrative and not a recording of a specific run. See [[Output-Formats-Gobuster]] for the meaning of each field.

## Security analysis and limitations

Gobuster generates many requests and is therefore observable. Web servers log each request, and a burst of nonexistent paths from one source is a recognisable pattern. DNS mode is visible to resolvers and authoritative servers. Rate limiting, web application firewalls, and simple thresholds can slow or block a scan. All use must stay inside authorized labs and private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16.

The tool has limits. It only finds names present in the wordlist. It does not crawl links, parse JavaScript, or discover parameters automatically. It does not prove that a found path is vulnerable. It cannot reliably handle applications that return identical responses for all paths, and its concurrency can overwhelm fragile servers. These limitations are discussed in [[False-Positives-Gobuster]] and [[Troubleshooting-Gobuster]].

> [!warning]+ Authorized use only
>
> Point Gobuster only at local VMs, intentionally vulnerable applications such as DVWA or Juice Shop running locally, private lab ranges, or systems with written permission. Never scan public websites or third-party DNS zones. Use dummy credentials and synthetic data.

## Advanced: performance, automation, and alternatives

Performance tuning centres on threads, timeouts, and wordlist size. [[Threads]] explains concurrency, and [[Timeouts]] explains how a slow target changes results. Increasing workers reduces runtime but raises load and error rates. A two-pass strategy with a small list followed by a targeted large list is usually faster overall than one huge run.

Automation is straightforward because results are plain text and quiet mode produces clean output. [[Automation-Gobuster]] covers parsing results with Python, chaining modes, and feeding discoveries into Nmap while enforcing scope. Store the command and tool version with every result file.

Alternatives include DirBuster, ffuf, feroxbuster, gobuster's sibling tools, and Burp Suite's content-discovery features. ffuf is a general fuzzer with a flexible filter language; feroxbuster adds recursive discovery. Choosing among them depends on the task, but the underlying request and response behaviour described in [[Gobuster-Architecture]] is the same.

## Summary

Gobuster is a Go-based brute-forcing tool with modes for directories, DNS, virtual hosts, generic fuzzing, cloud buckets, and TFTP. It is installed through Go, distribution packages, release binaries, or Docker, and version 3 uses a mode-based CLI. The core options control targets, wordlists, threads, status codes, sizes, headers, timeouts, and output. Its speed and simplicity make it the main content-discovery tool in this domain, but it finds only what the wordlist contains and its traffic is observable. All use must stay in authorized labs. Continue with [[Gobuster-Architecture]] for the internal behaviour.

## The mode-based command model in practice

Version 3.0 replaced the older single-tool design with strict modes. Each mode has its own option set, which means a flag valid in one mode may not exist in another. This is a source of confusion when reading older material, but it makes the tool easier to reason about once understood. A directory scan is a request-per-path operation, a DNS scan is a resolution-per-name operation, and a vhost scan is a request-per-Host operation. They share a pipeline but not a worker.

The general help command lists the available modes:

```bash
gobuster help
```

Mode-specific help lists the options:

```bash
gobuster help dir
gobuster dir --help
```

A useful habit is to run mode-specific help before a scan on a new installation. The CLI library changed in version 3.7, adding short options and clearer errors, so an option from an older build may have moved. Recording the installed version with every result makes a scan reproducible.

## Evolution of the tool

Understanding the changelog explains why tutorials disagree. Version 3.0 introduced strict mode separation and removed the `-m` mode selector. Version 3.1 added fuzz mode, S3 bucket enumeration, HTTP method selection, and patterns. Version 3.2 introduced GCS bucket enumeration and retry on timeout. Version 3.3 added TLS client certificates and fuzzing of POST bodies, headers, and basic authentication. Version 3.4 added TFTP mode. Version 3.5 added ranges to status code lists. Version 3.6 added wordlist offset, multiple exclusion lengths, and a fix for double slashes. Version 3.7 rewrote the CLI, added debug output, renamed the DNS CNAME flag, added HTTP status filters to vhost mode, and warned about forgotten `--append-domain`. Version 3.8 added dynamic hostname exclusion and a `--force` precheck override.

This history matters because a command written for one version can silently behave differently in another. The `-l` flag is a classic example: in older versions it excluded response lengths, while in version 3 it shows response length and `--exclude-length` performs filtering. Always check help rather than trusting memory.

## Installation verification and dependencies

After installation, confirm that the binary is on the path and that the version is expected:

```bash
command -v gobuster
gobuster version
```

A Go build needs Go 1.24 or newer for the current release. Verify with `go version`. If `go install` succeeds but the command is not found, the `$GOPATH/bin` directory is not in `PATH`; add it and open a new shell.

The binary has no runtime dependencies for ordinary scans, which makes it convenient on a minimal lab VM. Wordlists are separate data and must be installed or copied. TLS scans depend on the system certificate store unless `-k` is used; in a self-signed lab, `-k` is appropriate, but it must not hide errors on an authorized engagement.

## Choosing modes for a task

A directory scan answers "what paths exist on this site?" A DNS scan answers "what names exist under this domain?" A vhost scan answers "what sites exist on this address?" A fuzz scan answers "which values change this request?" Choose the mode that matches the question rather than running all modes by habit.

A typical lab sequence starts with DNS enumeration to discover names, then vhost discovery to see which names serve distinct applications, then directory enumeration on each confirmed application. Fuzzing follows when a parameter or header needs investigation. This order avoids sending directory requests to names that do not exist.

Cloud and TFTP modes are listed for completeness but are not part of the local-lab workflow in this domain. They enumerate S3 and GCS bucket names or TFTP files and require different authorization considerations. Mention them in notes for awareness, not as routine lab exercises.

## Extended security and troubleshooting context

Every mode generates traffic that can be logged. DNS mode appears in resolver logs, HTTP modes in web access logs, and vhost mode as varied Host headers. A web application firewall or rate limiter can interfere, producing 429 responses or timeouts that look like clean results. The precheck in directory and vhost modes and the wildcard check in DNS mode exist to catch environmental effects before they corrupt a result set.

Common problems are version syntax, wrong targets, unsuitable wordlists, and filtering errors. [[Troubleshooting-Gobuster]] gives a diagnostic sequence: confirm the target, check the version, run a minimal scan, add options one at a time, and use debug output. [[False-Positives-Gobuster]] covers result quality. [[Wordlists]] covers the data that drives the scan.

## Advanced use in a lab programme

Gobuster fits into a wider programme as the content-discovery stage. Its output feeds web testing with Burp Suite or ZAP in `05-Linux-and-Ethical-Hacking-Tools/Web-Security-Tools/`, and its DNS results feed host discovery. Because output is plain text, integration is a matter of shell pipelines and short scripts. Store raw output and metadata so a later reader can reproduce the run.

For detection engineering, the lab web server is a sensor. Run a scan, find the matching log entries, and write an alert based on request rate and path diversity rather than a single signature such as the default user agent. Replay saved output to test the rule repeatedly. This makes the offensive tool a measurement instrument for the defender.

## Common mistakes extended

Using version 2 syntax on version 3 is common. Assuming the tool finds every hidden path is wrong; it finds only wordlist entries. Treating a discovered path as a vulnerability is premature. Running high thread counts against a fragile server distorts results. Ignoring the precheck warning leads to meaningless results from a catch-all server. Pointing the tool at public systems violates the lab rules.

## References

- [Gobuster repository and README](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Gobuster releases](https://github.com/OJ/gobuster/releases) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [SecLists repository](https://github.com/danielmiessler/SecLists) — Daniel Miessler and contributors, current. Accessed 2026-11-25.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1083: File and Directory Discovery](https://attack.mitre.org/techniques/T1083/) — MITRE, current. Accessed 2026-11-25.
- [Go installation documentation](https://go.dev/doc/install) — Google, current. Accessed 2026-11-25.
