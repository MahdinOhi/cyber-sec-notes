---
title: Suspicious Process Lab
aliases:
  - Suspicious Process Detection Lab
  - Process Masquerading Exercise
tags:
  - operating-system-security
  - process-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Suspicious Process Lab

> [!info]+ Key idea
>
> Malicious processes often look suspicious because of what they do, not because of their name. In this lab a harmless Python script renames itself, forks a child, and opens a loopback listener. You then use ordinary Linux tools to find the mismatch between the visible name and the actual command line.

## Title and Objective

This lab is titled "Detecting suspicious process behaviour". Its objective is to teach an evidence-based workflow. You will create a benign simulation that copies common evasion traits, inspect it with several tools, and write down which observations are strong evidence and which are merely unusual.

By the end of this lab you will be able to:

1. List common process-level indicators such as masquerading, unusual parents, and unexpected listeners.
2. Compare `/proc/<pid>/comm` with `/proc/<pid>/cmdline` to detect a name mismatch.
3. Trace a process tree back to its parent using process identifiers.
4. Correlate a listening socket with the owning process.
5. Explain why a single indicator is weak without supporting context.

The theory behind this lab is in [[Suspicious-Process-Behavior]], [[Process-Masquerading]], [[Process-Tree-Analysis]], and [[Suspicious-Process-Python]].

## Difficulty

Intermediate. The simulation is short; the analysis requires careful comparison of several data sources.

## Learning Outcomes

After this lab you can build a safe lab simulation of suspicious behaviour, identify a renamed process through its command line, map a socket to a process, and describe how an analyst reduces false positives by combining signals. You can also explain the limits of name-based detection.

## Prerequisites

- An Ubuntu 24.04 LTS VM with snapshot support.
- Python 3.11 or newer.
- `procps`, `iproute2`, `lsof`, and `psmisc`.
- Completion of [[Linux-Process-Monitoring-Lab]] is helpful.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `python3` | Run the benign simulation | `python3 --version` |
| `ps` | Show command names and full command lines | `ps --version` |
| `ss` | List listening sockets and owning processes | `ss -ltnp` |
| `lsof` | List files and sockets held by the process | `lsof -v` |
| `/proc` | Compare `comm`, `cmdline`, and parent identifiers | `cat /proc/self/comm` |

Install missing packages with `sudo apt install procps iproute2 lsof psmisc` inside the VM.

## Lab Environment

> [!warning+] Benign simulation only
>
> Take a snapshot named `susproc-clean`. The script mimics suspicious traits but performs no malicious action: it renames its short process name, forks one child, and listens on loopback port 18080 inside the VM. Do not connect to it from outside the VM and do not add persistence or external network access. All output shown is illustrative and was not generated in the writing environment; identifiers will differ.

Work in `~/oslabs/suspicious-process`. The script writes one log file and holds a loopback socket while it runs.

## Initial Configuration

Prepare the workspace and confirm tools:

```bash
# Purpose: create the lab directory and verify the inspection tools.
mkdir -p ~/oslabs/suspicious-process
cd ~/oslabs/suspicious-process
for tool in python3 ps ss lsof pstree; do command -v "$tool"; done
```

## Safety Requirements

- Run the simulation only inside the VM and only on loopback address `127.0.0.1`.
- Stop the process at the end of the lab; do not leave a listener running.
- Do not connect to the listener from any other machine.
- Do not extend the script into persistence, injection, or external communication.
- Treat all process identifiers and port numbers in sample output as illustrative.

## Step-by-Step Procedure

1. Create `simulate.py` from the Commands and Scripts section.
2. Start it in the background and save the printed identifiers.
3. Run `ps -ef | grep kworker` and notice a name that resembles a kernel worker.
4. Run `ps -eo pid,ppid,comm,args` and compare the short name with the full command line.
5. Read `/proc/<pid>/comm` and `/proc/<pid>/cmdline` for the simulated process and explain the mismatch.
6. Use `pstree -ap` to find the child and its parent.
7. Run `ss -ltnp | grep 18080` to connect the listener to the process identifier.
8. Use `lsof -p <pid>` to confirm the socket and the script file are held by the same process.
9. Decide which indicators are strong and which could be benign, and record your reasoning.
10. Stop the simulation and confirm the listener is gone.

## Commands and Scripts

Save this as `simulate.py`. It is a benign role-play of suspicious traits for detection practice.

```python
import ctypes
import os
import socket
import subprocess
import time

libc = ctypes.CDLL("libc.so.6")
libc.prctl(15, b"kworker/0:0", 0, 0, 0)

print("sim pid={} ppid={}".format(os.getpid(), os.getppid()), flush=True)

child = subprocess.Popen(["sleep", "120"])
print("child pid={}".format(child.pid), flush=True)

listener = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
listener.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
listener.bind(("127.0.0.1", 18080))
listener.listen(5)
print("listener on 127.0.0.1:18080", flush=True)

time.sleep(120)
listener.close()
child.terminate()
```

`prctl` with option `15` sets the short process name. Only the `comm` field changes; the full command line in `/proc/<pid>/cmdline` still shows Python and the script name.

Inspect the simulation:

```bash
# Purpose: start the simulation and capture its identifiers.
python3 simulate.py > sim-out.txt &
PID=$!
sleep 2
cat sim-out.txt

# Purpose: search by the misleading short name.
ps -ef | grep '[k]worker'

# Purpose: compare short name with full arguments.
ps -eo pid,ppid,comm,args | grep -E 'kworker|simulate.py'

# Purpose: read the kernel views directly.
printf 'comm: '; cat "/proc/$PID/comm"
printf 'cmdline: '; tr '\0' ' ' < "/proc/$PID/cmdline"; echo

# Purpose: view the tree and the listening socket.
pstree -ap "$PID"
ss -ltnp | grep 18080
lsof -p "$PID" | grep -E 'simulate.py|TCP'

# Purpose: stop the simulation and verify cleanup.
kill "$PID"
sleep 1
ss -ltnp | grep 18080 || echo "listener removed"
```

## Expected Output

Illustrative `sim-out.txt` content:

```text
sim pid=24810 ppid=24550
child pid=24812
listener on 127.0.0.1:18080
```

Illustrative short-name search:

```text
labuser   24810 24550  0 12:20 ?        00:00:00 kworker/0:0
```

Illustrative name comparison:

```text
  PID  PPID COMM          ARGS
24810 24550 kworker/0:0   python3 simulate.py
24812 24810 sleep          sleep 120
```

Illustrative kernel views:

```text
comm: kworker/0:0
cmdline: python3 simulate.py
```

Illustrative tree and socket output:

```text
python3,24810
  └─sleep,24812

LISTEN 0 5 127.0.0.1:18080 0.0.0.0:* users:(("python3",pid=24810,fd=3))
```

Illustrative `lsof` excerpt:

```text
python3 24810 labuser  3u  IPv4 131402  0t0 TCP localhost:18080 (LISTEN)
python3 24810 labuser  4r  REG 8,1 780 131401 /home/lab/oslabs/suspicious-process/simulate.py
```

All identifiers and descriptors are examples. The teaching point is the mismatch between `comm` and `cmdline`, plus the child and socket owned by the same parent.

## Technical Explanation

Linux stores two different names for a process. The `comm` field is a short name limited to fifteen characters and is what `ps` shows by default in many formats. The `cmdline` field is the original argument vector. A program can change `comm` through `prctl(PR_SET_NAME)` without changing `cmdline`. That makes the short name unreliable as evidence on its own.

A process tree adds context. The simulation's `sleep` child has the Python process as its parent, and the Python process has the shell as its parent. An analyst who knows the normal tree for a host can spot an unusual branch quickly. A listener adds a third dimension: `ss` and `lsof` use kernel socket tables to identify which process owns a port.

```mermaid
flowchart TD
    A["Analyst sees name kworker"] --> B["Compare with full command line"]
    B --> C{"Names match?"}
    C -->|"no"| D["Investigate process tree and owner"]
    C -->|"yes"| E["Check other indicators"]
    D --> F["List listening sockets and open files"]
    F --> G["Combine evidence before judging"]
```

## Security Analysis

The indicators in this lab map to real techniques. Masquerading changes a visible name to blend in. Unexpected child processes can reveal a script launching tools. A loopback listener can be a local command channel or a development server. Each indicator alone has a benign explanation: a kernel thread really is named `kworker`, a build tool really does spawn children, and an application really may listen locally.

Good analysis combines signals and adds context. Check the executable path, command line, user, working directory, parent, network connections, and start time. Compare with a baseline of what normally runs on the host. On Windows, Sysmon process-creation events provide a durable record of these fields, as shown in [[Sysmon-Process-Lab]]. On Linux, audit rules can record executions for later review.

Name-based detection is weak. An attacker can also replace `argv[0]` or execute a binary through a trusted parent. Conversely, a legitimate tool may rename itself for branding. Treat the name as a hint, not a verdict, and record the evidence that supports a conclusion.

## Verification

- The simulation prints its own process identifier and a child identifier.
- The `comm` value is `kworker/0:0` while `cmdline` is `python3 simulate.py`.
- `pstree` shows the `sleep` child under the simulated process.
- `ss` maps port 18080 to the simulated process identifier.
- `lsof` shows both the script file and the listening socket for the same process.
- After `kill`, no listener remains on port 18080.
- No process named `kworker/0:0` remains in the lab process list.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ss -ltnp` shows no owner | Running without sufficient privileges or process already exited | Run as the same user and inspect while the process sleeps |
| `comm` shows `python3` not `kworker` | `prctl` call failed silently | Confirm `libc.prctl(15, ...)` is present and the kernel allows it |
| Port 18080 already in use | Another service occupies the port | Stop it inside the VM or change the port in both the script and the grep |
| `pstree` does not show the child | Child already finished | Increase the `sleep` duration in the script |
| `grep '[k]worker'` returns nothing | Process name truncated differently | Use `ps -eo pid,comm,args` and inspect all lines |
| Listener remains after kill | Child inherited the socket | Kill the child identifier as well and restore the snapshot |

## Cleanup

1. Confirm the process and child are gone with `pgrep -af simulate.py` and `pgrep -a sleep`.
2. Confirm no listener remains with `ss -ltnp | grep 18080`.
3. Remove the lab directory: `rm -rf ~/oslabs/suspicious-process`.
4. Shut down the VM and restore the `susproc-clean` snapshot.

## Review Questions

1. What is the difference between `comm` and `cmdline` on Linux?
2. Why is a process name weak evidence on its own?
3. How does `ss -ltnp` help attribute a socket to a process?
4. Give one benign explanation for each indicator shown in this lab.
5. Why should an analyst compare against a host baseline?
6. What extra evidence would you collect before calling this simulation malicious?

## References

- [prctl(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/prctl.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [proc(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ss(8) — Linux man-pages](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [lsof(8) — Linux man-pages](https://man7.org/linux/man-pages/man8/lsof.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Masquerading](https://attack.mitre.org/techniques/T1036/) — MITRE, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE, current. Accessed 2026-11-25.
- [Python socket documentation](https://docs.python.org/3/library/socket.html) — Python Software Foundation, Python 3.11+. Accessed 2026-11-25.
