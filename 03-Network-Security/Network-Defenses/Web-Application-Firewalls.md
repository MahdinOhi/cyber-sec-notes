---
title: Web Application Firewalls
aliases:
  - WAF
  - HTTP Application Firewall
tags:
  - network-security
  - firewalls
  - web
  - owasp
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Web Application Firewalls

> [!info]+ Key idea
>
> A web application firewall (WAF) filters HTTP traffic to and from a web application, blocking attacks such as SQL injection and cross-site scripting that a network firewall cannot see. It is a specialized application-layer control, not a replacement for secure coding.

## What a WAF does

A web application firewall inspects HTTP requests and responses and applies rules to detect and block attacks. It usually runs as a reverse proxy in front of the application, so clients connect to the WAF rather than directly to the server. This position lets it examine URLs, headers, cookies, and bodies before they reach the application.

The need arises because web applications accept untrusted input. An attacker can place SQL syntax in a form field or a script tag in a comment. A network firewall sees only "TCP port 443" and permits it. A WAF understands that the content is malicious. OWASP describes a WAF as a security control that inspects HTTP traffic and applies rules to identify and block attacks, complementing but not replacing secure development.

## Typical attacks a WAF addresses

- SQL injection (SQLi): inserting database syntax into input to manipulate queries.
- Cross-site scripting (XSS): injecting script into content that other users view.
- Cross-site request forgery (CSRF), though this is often better handled in the application.
- Path traversal: using `../` sequences to read files outside the web root.
- Local and remote file inclusion.
- HTTP protocol violations and malformed requests.
- Request smuggling and header manipulation.
- Automated abuse such as credential stuffing, when combined with rate limiting.

The OWASP Top Ten is the standard reference for web application risks; a WAF covers several items but not all of them.

## Architecture

```mermaid
flowchart LR
    C["Web client"]
    W["WAF / reverse proxy<br/>rule engine"]
    A["Web application"]
    R["Rule sets<br/>OWASP CRS, custom"]
    L["Alerts and logs"]

    C -->|"HTTP/HTTPS request"| W
    R --> W
    W -->|"clean request"| A
    W -->|"blocked request"| L
    A --> W
    W --> C
    W --> L
```

The WAF sits between clients and the application. Rules may be a general-purpose set such as the OWASP Core Rule Set (CRS), custom rules, or both. Clean requests are forwarded; malicious requests are blocked and logged. Because the WAF sees every request, it is also a useful source of security telemetry.

## Detection and prevention modes

- Detection or monitor mode: the WAF logs what it would block but allows the traffic. This is essential for learning legitimate traffic patterns and tuning out false positives.
- Prevention or blocking mode: the WAF actively denies matching requests.

Deploying directly in blocking mode with an untuned rule set often breaks applications, because legitimate input can resemble attack patterns. The standard approach is monitor, tune, then block.

## Rule sets

The OWASP Core Rule Set is a widely used open-source collection of rules organized by category, such as request limits, protocol enforcement, SQL injection, and XSS. Each rule has an ID and a severity score. ModSecurity is a WAF engine that can load CRS rules and runs as a module in nginx, Apache, and IIS.

A simplified ModSecurity-style rule to detect a suspicious parameter might look like this:

```text
# Illustrative ModSecurity rule syntax (lab only)
SecRule ARGS "@rx (?i)(union\s+select|or\s+1=1)" \
  "id:10010,phase:2,deny,status:403,log,msg:'Possible SQL injection'"
```

Explanation: `SecRule` defines a rule. `ARGS` targets request parameters. The regular expression looks for SQL injection patterns, case-insensitively. `phase:2` processes the request body. `deny` blocks the request, `status:403` sets the response code, `log` records it, and `msg` supplies a label. In practice, use the maintained CRS rules rather than writing your own from scratch; hand-written patterns miss variants and create false positives.

> [!warning]+ Access-affecting configuration
>
> Enabling a WAF in blocking mode can deny legitimate users and break application functions. Start in detection mode, keep console access to the server, take a configuration snapshot, and roll back by disabling the rule set or reverting the configuration. Always test with a lab application first.

## Implementation example: ModSecurity with nginx

A minimal lab setup installs ModSecurity and the OWASP CRS, then enables detection mode.

```bash
# Purpose: install ModSecurity and CRS on a lab Ubuntu web server (Ubuntu 24.04)
sudo apt-get update
sudo apt-get install -y libnginx-mod-modsecurity nginx
sudo git clone --depth 1 https://github.com/coreruleset/coreruleset.git /etc/nginx/modsec/coreruleset
sudo cp /etc/nginx/modsec/coreruleset/crs-setup.conf.example /etc/nginx/modsec/coreruleset/crs-setup.conf
sudo nginx -t && sudo systemctl reload nginx
```

Explanation: the first line installs the nginx module and web server. The CRS rules are cloned from the official repository into the configuration directory. `crs-setup.conf.example` is copied to the active file. `nginx -t` validates configuration before reloading. Include the CRS files in the ModSecurity configuration and set the rule engine to DetectionOnly first. Exact include paths vary by package version; verify against the official CRS and ModSecurity documentation rather than copying blindly. Rollback: set the engine off or restore the previous nginx configuration, then reload.

## Testing the WAF

Generate benign attack-like traffic against your own lab application:

```bash
# Purpose: safe WAF test requests against a lab application
curl -sS -o /dev/null -w "%{http_code}\n" "http://lab.local/?id=1"
curl -sS -o /dev/null -w "%{http_code}\n" "http://lab.local/?id=1%20UNION%20SELECT%20password%20FROM%20users"
curl -sS -o /dev/null -w "%{http_code}\n" "http://lab.local/?q=%3Cscript%3Ealert(1)%3C/script%3E"
```

The first request should return 200. In detection mode the malicious-looking requests also return 200 but generate alerts; in prevention mode they should return 403. Review the ModSecurity audit log to see which rule IDs matched. Never send these requests to systems you do not own.

## Limitations and misconceptions

- A WAF does not fix insecure code. It is a filter, not a patch, and bypasses exist.
- Signature-based rules miss novel attacks; anomaly scoring helps but is not complete.
- Encrypted traffic requires TLS termination at the WAF to inspect content.
- False positives are common with rich input such as HTML editors or APIs.
- A WAF cannot stop authentication abuse without rate limiting and identity controls.
- Misconfigured WAFs can leak the fact that they are present, inviting bypass attempts.

OWASP explicitly states that a WAF should be part of a broader application security programme, including secure coding and testing.

## Detection engineering value

WAF logs are rich. Correlating rule IDs, source addresses, and paths can reveal scanning campaigns, repeated SQL injection attempts, or a sudden spike in blocked requests. This is a high-value input to a SIEM and complements network IDS alerts, which operate at a lower level. [[Firewall-Logging]] covers general log design; WAF logs should follow the same principles of structure and centralization.

## Verification checklist

1. Deploy in detection mode and confirm normal application traffic is logged but not blocked.
2. Send safe attack-like requests and confirm the expected rule IDs fire.
3. Tune rules that match legitimate traffic.
4. Switch to prevention mode and confirm malicious requests return a block response.
5. Confirm logs reach the central collector and alerts are actionable.

## References

- [OWASP: Web Application Firewall](https://owasp.org/www-community/Web_Application_Firewall) — OWASP, current. Accessed 2026-11-23.
- [OWASP Core Rule Set Documentation](https://coreruleset.org/docs/) — OWASP CRS project, current. Accessed 2026-11-23.
- [OWASP Top Ten](https://owasp.org/www-project-top-ten/) — OWASP, 2021. Accessed 2026-11-23.
- [ModSecurity Documentation](https://github.com/owasp-modsecurity/ModSecurity/wiki) — OWASP ModSecurity project, current. Accessed 2026-11-23.
- [nginx Documentation: ModSecurity module](https://nginx.org/en/docs/http/ngx_http_modsecurity_module.html) — nginx, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
