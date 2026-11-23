---
title: Complete Mediation
aliases:
  - Complete Mediation Principle
  - Check Every Access
tags:
  - system-security
  - fundamentals
  - principles
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Complete Mediation

> [!info]+ Key idea
>
> Every access to every protected object must be checked, at the moment it happens, by a mechanism that cannot be bypassed. Checking once and trusting the result later — through a cache, a saved token, or an earlier decision — breaks this principle.

## Definition and origin

Complete mediation is one of the eight principles in Saltzer and Schroeder's 1975 paper. Their formulation is direct: every access to every object must be checked for authority, and the check must not be bypassable. The check must happen each time, because permissions can change between two accesses.

The principle has three requirements:

- Every object is covered. There is no unprotected back door, alternate path, or privileged shortcut.
- Every access is checked. A check performed at login does not authorise a file read eight hours later.
- The check cannot be bypassed. Attackers must not be able to invoke the object through a different interface that skips the check.

It is easy to state and hard to implement, because real systems are full of shortcuts added for speed: caches, saved sessions, direct memory access, and internal APIs that trust their callers.

> [!note]+ Why checking at login is not enough
>
> Login establishes identity. It does not establish that the user is still allowed to read a particular file. If that user is moved to another team or their account is disabled, a system relying on the login-time decision keeps granting access.

## Mediation at the system layer

Operating systems are built around this idea. When a process opens a file, the kernel checks the request against the process's credentials and the file's permissions at that moment. It does not rely on a decision made when the process started. On Windows, the security reference monitor performs a similar check using access tokens and security descriptors.

This is why the kernel is described as a reference monitor (an abstraction for a component that mediates all accesses and is tamperproof, always invoked, and small enough to verify). A reference monitor that can be bypassed is not a reference monitor, and systems that approximate one still depend on every component cooperating.

The practical consequence for host security is that lower layers matter. If an attacker can modify the kernel or run with kernel privileges, mediation can be disabled, and no application-level check will help. [[What-Is-a-Computer-System]] introduced this dependency; [[Security-Boundaries-and-Trust-Boundaries]] formalises it.

## Failure mode 1: stale authorisation and caches

Caching an authorisation decision improves performance but creates a window in which the decision is wrong. Suppose a system reads a user's role once at login and stores it in the session. If an administrator revokes that role, the session keeps its old value until it expires or is invalidated.

The same problem appears in:

- Web application sessions that store permissions at sign-in.
- API gateways that cache token validation results.
- DNS or directory lookups reused beyond their time-to-live.
- File handles opened with permissions that are later tightened. An already-open descriptor may remain readable.
- Sudo's timestamp: after a successful password entry, sudo grants a short grace period (commonly 15 minutes by default on many systems) in which further commands need no password. This is a deliberate performance trade-off; the `-k` flag invalidates it immediately.

```bash
# Invalidate the current user's cached sudo authentication.
sudo -k

# The next sudo command will require a password again.
sudo -v
# Example output (illustrative)
# [sudo] password for labuser:
```

`sudo -k` "kills" the cached timestamp; `sudo -v` validates credentials, refreshing the timestamp after prompting. These are useful when stepping away from a shared console or after a role change.

The general rule for caches: if a decision is cached, there must be a bounded lifetime and a way to revoke it. Shorter lifetimes are safer but cost more checks. The trade-off is a form of the availability tension discussed in [[Security-Objectives-CIA-Triad]].

## Failure mode 2: time-of-check to time-of-use

A time-of-check to time-of-use (TOCTOU, pronounced "tock-too") race occurs when a program checks a property, then uses the object, and an attacker changes the object between the two steps. The check was accurate; the use was not.

The classic example is a privileged program that verifies a file is safe and then opens it by path. If an attacker can replace the path with a symbolic link between the check and the open, the program opens a different file with its elevated privileges.

```mermaid
sequenceDiagram
    participant A as Attacker
    participant P as Privileged program
    participant FS as Filesystem
    P->>FS: check /tmp/lab/input.txt (is it safe?)
    FS-->>P: yes, regular file owned by labuser
    A->>FS: replace path with symlink to /etc/shadow
    P->>FS: open /tmp/lab/input.txt
    FS-->>P: returns contents of /etc/shadow
    Note over P,FS: The check and the use refer to different objects
```

The fix is to eliminate the gap: open the file once, then check the description of the already-open object, or use an interface that performs check and use atomically (as one indivisible operation). On Linux, `openat2` with `RESOLVE_*` flags and the `O_NOFOLLOW` flag help; file descriptors should be used after opening rather than re-resolving the path.

TOCTOU bugs are a category of [[Integrity]] failure too, because the attacker changes the meaning of an object after it was validated. MITRE CWE-367 catalogues this weakness class.

## Failure mode 3: bypass through another interface

A check implemented in one code path is useless if another path reaches the object without it. Common examples include:

- An application that checks permissions in its web interface but exposes an API endpoint that skips the check.
- A management tool that writes directly to a database, bypassing application authorisation.
- A service that authenticates on the first request of a connection but trusts later requests on the same connection without revalidation.
- A file protected by permissions but readable through a backup copy or a debug interface.
- Windows permissions that are bypassed by a process running with a privileged token, because the check is made against a different identity.

[[Attack-Surface]] is closely related: every additional interface is another path that must mediate access. Reducing interfaces reduces the number of places where mediation can be forgotten.

## Complete mediation in practice

### File access

The kernel checks permissions on `open()`. It does not re-check on every `read()` from an already-open descriptor — this is a deliberate practical limit. If a file's permissions are tightened after opening, an existing handle may still work. Services that need to honour revocation immediately must close and reopen handles or use a design that checks at each operation.

### Elevated privileges

sudo demonstrates both good and imperfect mediation. Each invocation checks the sudoers policy and logs the command, but the cached timestamp means the password check is not repeated for every command. A policy change in sudoers takes effect for new invocations, not for an already-started root process.

### Authentication sessions

A session token is a cached authentication decision. Good designs give it a short lifetime, bind it to a context (device, network, or IP range), support immediate revocation, and require reauthentication for sensitive actions. [[Authenticity]] covers the credential side; [[Security-Lifecycle]] covers revocation when a person leaves.

### Revocation

Complete mediation is what makes revocation meaningful. Revoking a certificate, disabling an account, or removing a group membership only works if some check consults the current state. A system that caches the old state indefinitely cannot revoke anything. This is why certificate revocation lists and online status protocols exist, and why they must actually be consulted.

> [!important]+ A design question to ask
>
> "If I revoke this permission right now, how long until it takes effect?" Any answer longer than the system's tolerance is a complete-mediation gap.

## Verification in a lab

A simple demonstration of stale permissions uses two shells and a file. The following is read-only apart from creating and deleting a lab file; use a scratch directory.

```bash
# Lab-only demonstration. Work in a scratch directory.
mkdir -p ~/mediation-lab
echo "lab data" > ~/mediation-lab/notes.txt

# Shell 1: open the file and keep a reader alive.
python3 -c "f=open('$HOME/mediation-lab/notes.txt'); print('opened'); import time; time.sleep(60)" &
READER_PID=$!

# Shell 2: tighten permissions after the open.
chmod 600 ~/mediation-lab/notes.txt

# The already-open reader can still read, because the check happened at open time.
ps -p "$READER_PID" -o pid,cmd
# Example output (illustrative)
#     PID CMD
#    4321 python3 -c f=open(...); print('opened'); import time; time.sleep(60)
```

The point is not that Linux is wrong — rechecking every read would be expensive and would not help with memory already copied into the process. The point is that "permission changed" and "access stopped" are different events, and security designs must state which one they guarantee.

A more direct check of current permissions uses `stat`:

```bash
stat -c '%a %U:%G %n' ~/mediation-lab/notes.txt
# Example output (illustrative)
# 600 labuser:labuser /home/labuser/mediation-lab/notes.txt
```

Clean up with `rm -rf ~/mediation-lab` when finished, and stop the background process with `kill "$READER_PID"` if it is still running.

## Detection and mitigation

- Keep authorisation decisions close to the operation they protect.
- Give cached decisions a short, explicit lifetime and support immediate revocation.
- Avoid re-resolving paths after a check; operate on file descriptors or handles.
- Audit every interface that can reach a protected object, including APIs, CLI tools, and internal endpoints.
- Test revocation: disable an account or remove a role in a lab and confirm access stops promptly.
- Log authorisation failures as well as successes, because repeated denials reveal probing.
- Prefer system mechanisms (kernel permissions, mandatory access control) over application-only checks, because they mediate at a lower layer.

## Advanced considerations

Performance is the reason complete mediation is often compromised. Checking a policy on every operation can be expensive at high request rates. Designs respond with short-lived caches, batching, and decision delegation — all of which reintroduce a window. The engineering task is to make that window smaller than the value of attacking it.

In distributed systems, mediation spans trust boundaries. A gateway may authenticate a request, then pass it to a service that trusts the gateway's assertion. If an attacker can reach the service directly, bypassing the gateway, the assertion means nothing. This is the same bypass problem at network scale and is one reason for service meshes and signed internal tokens.

Hardware can help. Processors with capability-based protection or memory tags can mediate access at a very low level with less overhead than software checks. These are advanced topics in `06-Operating-System-Security/`.

## Summary

Complete mediation requires that every access be checked at the moment of use, by an unbreakable mechanism. It fails through cached authorisation, TOCTOU races, and alternate interfaces that skip the check. The practical tests are: does revocation take effect promptly, and is there any path to the object that avoids the check? Getting this right makes least privilege and fail-safe defaults meaningful.

## References

- [The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/) — J. H. Saltzer and M. D. Schroeder, Proceedings of the IEEE, 63(9), September 1975. Accessed 2026-11-23.
- [MITRE CWE-367: Time-of-check Time-of-use (TOCTOU) Race Condition](https://cwe.mitre.org/data/definitions/367.html) — MITRE, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [sudo manual page](https://www.sudo.ws/docs/man/sudo.man/) — sudo Project, current. Accessed 2026-11-23.
- [openat2(2) manual page](https://man7.org/linux/man-pages/man2/openat2.2.html) — Linux man-pages project, current. Accessed 2026-11-23.
