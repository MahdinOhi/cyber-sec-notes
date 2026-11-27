---
title: Gobuster Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, enumeration, web-security, gobuster, directory-brute-force]
url: https://github.com/OJ/gobuster
related_modules: ["07-Web-Security", "08-Penetration-Testing", "16-OSINT-and-Information-Gathering"]
---

# Gobuster Cheat Sheet

> [!info]+ Key idea
>
> Gobuster is a command-line tool that discovers hidden web paths, DNS names, and virtual hosts by trying lists of candidate names. Use it only against your own lab or a target you are authorized to test.

## 1. Topic and purpose

Gobuster is written in Go and maintained as an open-source project. The name comes from "Go" and "brute force". The tool sends many requests in a short time. Each request asks for a possible path or name. If the server answers in a way that suggests the path exists, Gobuster prints it.

The main use is content discovery. Web applications often leave files or folders behind. Examples include `/backup`, `/admin`, `/old`, and `.git`. Finding these paths can reveal information. In a lab, this teaches how attackers map an application before testing it.

Gobuster supports several modes. The `dir` mode finds paths on a web server. The `dns` mode finds subdomains. The `vhost` mode finds virtual hosts on the same address. The `fuzz` mode replaces a marked part of a URL with a word. Each mode uses the same idea with a different target.

> [!warning]+ Authorized use only
>
> Gobuster sends many requests. A large word list can overload a small server. Use a small list in your lab and keep the thread count low. Do not run it against sites you do not own.

## 2. Prerequisites

- A compiled Gobuster binary or a Go toolchain to install it.
- A lab web server such as a local Nginx container or OWASP Juice Shop.
- A word list. Create a small synthetic list for practice.
- Basic knowledge of HTTP status codes and DNS.
- Written permission for any non-lab target.

## 3. How discovery works

Gobuster takes a word list and appends each word to a base URL. It then reads the status code of the response. By default it reports codes 200, 204, 301, 302, 307, and 403. A 200 means the page exists. A 301 or 302 means a redirect. A 403 means the path exists but access is denied. All of these can be interesting.

```mermaid
flowchart TD
  A["Base URL plus word"] --> B["Send HTTP request"]
  B --> C{"Status code interesting"}
  C -->|Yes| D["Print result"]
  C -->|No| E["Skip silently"]
```

The diagram shows the decision for one word. Gobuster repeats this for every word in the list. Speed comes from running many requests in parallel. The `-t` flag controls that parallelism.

## 4. Command and flag summary

| Command or flag | Syntax | Purpose |
|---|---|---|
| Directory mode | `gobuster dir` | Find paths on a web server |
| DNS mode | `gobuster dns` | Find subdomains |
| Vhost mode | `gobuster vhost` | Find virtual hosts |
| Fuzz mode | `gobuster fuzz` | Replace a marked part of a URL |
| Target URL | `-u URL` | Base address for dir, vhost, or fuzz mode |
| Word list | `-w FILE` | File of candidate words |
| Domain | `-d DOMAIN` | Domain for dns mode |
| Threads | `-t N` | Number of parallel workers |
| Extensions | `-x EXT1,EXT2` | Append extensions to each word |
| Status codes | `-s CODES` | Codes to report |
| Output file | `-o FILE` | Write results to a file |
| User agent | `-a STRING` | Set the User-Agent header |
| Quiet mode | `-q` | Hide the banner and status lines |

## 5. Syntax and examples

```bash
# Directory discovery against a local lab. Use a small synthetic word list.
gobuster dir -u http://lab-app.local -w /labs/words.txt -t 10

# Add likely file extensions.
gobuster dir -u http://lab-app.local -w /labs/words.txt -x php,txt,html -t 10

# Save results and show only interesting lines.
gobuster dir -u http://lab-app.local -w /labs/words.txt -o /labs/gobuster-dir.txt -q

# Discover subdomains for a lab domain.
gobuster dns -d lab.local -w /labs/subdomains.txt -t 10

# Discover virtual hosts on one address.
gobuster vhost -u http://lab-app.local -w /labs/vhosts.txt
```

```text
Generic directory form:
gobuster dir -u BASE_URL -w WORD_LIST [-t THREADS] [-x EXTENSIONS] [-o OUTPUT]
```

Flag names are stable across recent releases, but defaults can change. Check `gobuster dir --help` and `gobuster --version` on your installation. Any flag you have not checked is `UNVERIFIED` for your version.

## 6. Parameters explained

The `-u` flag sets the base URL. Do not add a trailing slash unless the application needs it. The `-w` flag points to a plain text word list with one word per line. The `-t` flag sets parallel workers. A higher value is faster but more likely to upset a small server.

The `-x` flag appends extensions. A value of `php,txt` tries `admin.php` and `admin.txt` for each word. The `-s` flag replaces the default status codes. Use it when you want to include a code such as 500. The `-o` flag writes results to a file. The `-a` flag changes the User-Agent string. The `-q` flag reduces screen noise.

The `-k` flag skips TLS certificate validation. Use it only in a lab with a self-signed certificate. The `-P` flag sets a proxy URL. The `-H` flag sets custom headers. These options help when the lab sits behind a proxy or needs a header.

## 7. Practical examples in an authorized lab

### Example A: create a synthetic word list

```bash
# Create a tiny list for a local lab. These names are invented for the exercise.
cat > /labs/words.txt <<'EOF'
admin
backup
docs
images
login
old
reports
test
EOF
```

This list is intentionally small. It demonstrates the method without a heavy load. A real exercise uses a larger curated list, but a beginner should start small.

### Example B: run directory discovery

```bash
gobuster dir -u http://lab-app.local -w /labs/words.txt -t 5 -o /labs/dir-result.txt
```

Run this against a server you control. Watch the response codes. Open each reported path in a browser to confirm it. A 403 response still tells you the path exists.

### Example C: fuzz a parameter name

```bash
gobuster fuzz -u "http://lab-app.local/page?GUWORD=value" -w /labs/words.txt
```

The `GUWORD` marker is replaced by each word. Use fuzz mode carefully. Every request is a real request to the lab server.

## 8. Output format and interpretation

Gobuster prints a banner at start. It then prints one line per discovered path. A typical line contains the path, a status code, and a response size. Example: `/admin (Status: 301) [Size: 178]`. The size is the length of the response body in bytes.

A redirect is worth following. Use `curl -L` in the lab to see the destination. A 403 response may indicate a protected folder. A 200 response with a small size may be a default page. Do not assume every result is useful.

The `-o` output file contains the same lines without the progress display. Use it as evidence in a lab report. Include the command and word list name with the results.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `unable to connect` | Target is down or address is wrong | Check the lab server and URL |
| No results found | Word list is too small | Add more synthetic words |
| Many false 200 results | Server returns a catch-all page | Compare response sizes |
| `too many open files` | Thread count too high | Lower `-t` |
| TLS certificate error | Self-signed certificate | Use `-k` only in the lab |
| `401 Unauthorized` | Lab needs credentials | Add headers with `-H` |
| Very slow run | Low thread count or slow server | Increase `-t` slightly |

## 10. Troubleshooting

Check connectivity first with `curl -I http://lab-app.local`. If that fails, Gobuster will also fail. Next check the word list path. A wrong path produces an immediate file error. Next check the status codes. If the lab server answers every request with 200, the default filter is useless. Compare response sizes instead.

For DNS mode, confirm the domain uses a resolver that knows your lab names. A public resolver will not know a private lab domain. For vhost mode, confirm the server actually uses virtual hosts. A server with a single site will return the same page for every host header.

## 11. Security considerations

- Keep the thread count low in a shared lab. High rates can look like a denial of service.
- Own the word list you use. Do not download unknown lists from untrusted sites.
- Results may reveal sensitive paths. Store the output file securely.
- Do not test public websites without written permission and a rate limit agreement.
- Respect the lab environment. Restore a snapshot if a scan changes state.

## 12. Limitations

Gobuster only finds names that appear in the word list. It cannot guess a random token. It does not understand application logic. It does not test whether a path is vulnerable. It only reports that a path responded. A catch-all page can produce many false results. Vhost and DNS modes depend on correct name resolution and server configuration.

## 13. A repeatable learning workflow

1. Confirm the lab target is reachable.
2. Write a short scope note with the base URL.
3. Create a small synthetic word list.
4. Run a directory scan with five threads.
5. Open each result in the browser and record what it is.
6. Try one extension scan with a single extension.
7. Save the output file and compare two runs.
8. Delete the output when the exercise is complete.

## 14. Key terms

A word list is a file of candidate names. A thread is a worker that sends requests. A status code is a three-digit response result. A virtual host is a separate site served from one address. A subdomain is a name below a parent domain. A false positive is a result that looks useful but is not.

A catch-all page is a page returned for any unknown path. Response size is the byte length of the response body. An extension is a suffix such as `.php` or `.txt`. Rate limiting means controlling how many requests you send per second. Use these terms when you document a discovery exercise.

## 15. Study questions

Question: What does a 403 response mean during a directory scan? Answer: It means the server understands the path but refuses access. The path may still be useful. Record it and check it in a browser.

Question: Why should a beginner use a small word list? Answer: A small list is fast and easy to understand. You can check every result by hand. A huge list produces noise and may overload a small lab server.

Question: What is the difference between DNS mode and vhost mode? Answer: DNS mode finds names that resolve to addresses. Vhost mode finds site names that a web server accepts in the Host header. A vhost may exist without a DNS record in a lab.

Question: What does the `-t` flag control? Answer: It sets the number of parallel workers. More workers increase speed. Too many workers can cause errors or disturb a fragile server.

Question: Why compare response sizes? Answer: A server may return the same page for every unknown path. The status code is then always 200. Response sizes help you spot the pages that are different.

## 16. Summary

Gobuster answers a narrow question: which names does this server or resolver accept? It answers quickly and with little setup. That makes it a good first tool for content discovery. Remember that a result is a name, not a vulnerability. Confirm each path by hand and write down what it does. Keep the list small and the thread count low while you learn.

## References

- [Gobuster project repository](https://github.com/OJ/gobuster) — OJ and contributors. Accessed 2026-11-27.

Related vault paths: `07-Web-Security/`, `08-Penetration-Testing/`, `16-OSINT-and-Information-Gathering/`.
