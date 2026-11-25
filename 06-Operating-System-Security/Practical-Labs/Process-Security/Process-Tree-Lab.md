---
title: Process Tree Lab
aliases:
  - Linux Process Tree Lab
  - Parent Child Process Exercise
tags:
  - operating-system-security
  - process-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Tree Lab

> [!info]+ Key idea
>
> Linux processes form a tree: every process except the initial one has a parent. In this lab you create a small tree of harmless Python processes, view it with `pstree` and `ps`, read parent identifiers from `/proc`, and observe what happens to children when their parent dies.

## Title and Objective

This lab is titled "Building and inspecting a process tree". Its objective is to make the parent-child relationship concrete. You will fork a three-level tree, identify each node by process identifier and parent identifier, and then terminate the root to see children reparented to the system init process.

By the end of this lab you will be able to:

1. Explain what `fork` creates and how the child differs from the parent.
2. Find a process's parent identifier with `ps`, `/proc`, and Python.
3. Draw the resulting tree from observed identifiers rather than from memory.
4. Describe what happens to orphaned processes on Linux.
5. Explain why process trees matter for intrusion analysis.

The theory behind this lab is in [[Parent-and-Child-Processes]], [[Fork-and-Exec-OS]], [[Process-Identifiers]], and [[Process-Tree-Analysis]].

## Difficulty

Beginner to intermediate. The Python program is short and the commands are read-only observations.

## Learning Outcomes

After this lab you can interpret a `ps --forest` listing, read the parent field from `/proc/<pid>/stat`, explain why a process tree is a useful detection surface, and recognise that a sudden change of parent can be normal behaviour after a crash.

## Prerequisites

- An Ubuntu 24.04 LTS VM with snapshot support.
- Python 3.11 or newer.
- `procps` for `ps` and `pstree` from the `psmisc` package.
- Basic Python knowledge: functions and `os.fork`.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `python3` | Create the process tree with `os.fork` | `python3 --version` |
| `pstree` | Display the tree graphically in text | `pstree --version` |
| `ps` | Show process identifiers, parents, and commands | `ps --version` |
| `/proc` | Expose the parent identifier in `stat` and `status` | `cat /proc/self/status` |

Install missing tools with `sudo apt install procps psmisc` inside the VM.

## Lab Environment

> [!warning+] Lab-only process creation
>
> Take a snapshot named `proctree-clean` before starting. The Python program creates only seven short-lived processes that sleep. Do not run it on a shared host and do not send signals to processes you did not start. All output shown is illustrative and was not generated in the writing environment; your process identifiers will differ.

Work in `~/oslabs/process-tree`. The lab writes one Python file and a record of the observed tree.

## Initial Configuration

Prepare the workspace and confirm tools:

```bash
# Purpose: create the lab directory and verify the required commands.
mkdir -p ~/oslabs/process-tree
cd ~/oslabs/process-tree
python3 --version
command -v pstree
command -v ps
```

## Safety Requirements

- Run the tree program only inside the VM.
- Kill only the root process identifier printed by the program.
- Do not use `kill -9` on any system process.
- Keep the number of children small; this lab uses two per level.
- Treat all process identifiers in sample output as illustrative.

## Step-by-Step Procedure

1. Create `tree.py` from the Commands and Scripts section.
2. Start it in the background and save its output: `python3 tree.py > tree-out.txt &`.
3. Read `tree-out.txt` and note the root process identifier and the seven node names.
4. Run `pstree -ap <root-pid>` and confirm the shape matches the program's design.
5. Run `ps -o pid,ppid,stat,cmd --forest -g <process-group>` or filter with `grep tree.py` to see the parent column.
6. Pick one leaf process identifier and read `/proc/<pid>/stat`; field four is the parent identifier.
7. Compare the `/proc` parent value with the value shown by `ps`.
8. Terminate the root with `kill <root-pid>` and recheck one surviving child's parent identifier from `/proc`.
9. Explain why the child's parent changed even though the child itself never called `fork` again.
10. Wait for all remaining children to exit and confirm no lab processes remain.

## Commands and Scripts

Save this as `tree.py`. It creates a root with two children and four grandchildren, then keeps the tree alive for inspection.

```python
import os
import time


def node(name, depth):
    print("pid={} ppid={} name={}".format(
        os.getpid(), os.getppid(), name), flush=True)
    if depth == 0:
        time.sleep(45)
        return
    children = []
    for index in range(2):
        child = os.fork()
        if child == 0:
            node("{}-c{}".format(name, index), depth - 1)
            os._exit(0)
        children.append(child)
    for _ in children:
        os.wait()


node("root", 2)
```

Build and inspect the tree:

```bash
# Purpose: start the tree in the background and capture its identifiers.
python3 tree.py > tree-out.txt &
ROOT=$!
sleep 1
cat tree-out.txt

# Purpose: display the tree using the captured root identifier.
pstree -ap "$ROOT"

# Purpose: list all lab processes with their parent identifiers.
ps -eo pid,ppid,stat,cmd | grep '[t]ree.py'

# Purpose: read the parent field directly from the kernel.
LEAF=$(ps -eo pid,cmd | awk '/[r]oot-c0-c0/{print $1}' | head -n 1)
awk '{print "ppid=" $4}' "/proc/$LEAF/stat"
grep -E '^(Name|State|Pid|PPid):' "/proc/$LEAF/status"

# Purpose: terminate the root and watch reparenting.
kill "$ROOT"
sleep 1
awk '{print "ppid after kill=" $4}' "/proc/$LEAF/stat"
```

The pattern `[t]ree.py` prevents the `grep` command itself from appearing in the result.

## Expected Output

Illustrative `tree-out.txt` content:

```text
pid=22104 ppid=21880 name=root
pid=22105 ppid=22104 name=root-c0
pid=22107 ppid=22105 name=root-c0-c0
pid=22108 ppid=22105 name=root-c0-c1
pid=22106 ppid=22104 name=root-c1
pid=22109 ppid=22106 name=root-c1-c0
pid=22110 ppid=22106 name=root-c1-c1
```

Illustrative `pstree -ap 22104` output:

```text
python3,22104
  ├─python3,22105
  │   ├─python3,22107
  │   └─python3,22108
  └─python3,22106
      ├─python3,22109
      └─python3,22110
```

Illustrative `ps` excerpt:

```text
  PID  PPID STAT CMD
22104 21880 S    python3 tree.py
22105 22104 S    python3 tree.py
22107 22105 S    python3 tree.py
```

Illustrative reparenting result:

```text
ppid=22105
ppid after kill=1
```

The new parent `1` is the init process in the VM. On systems using a subreaper, the new parent may be a different process; the important observation is that the parent changed.

## Technical Explanation

`fork` creates a near copy of the calling process. The new process receives a new process identifier and a parent identifier equal to the caller's identifier. Both processes continue from the same point in the program, but the child sees a return value of zero from `fork` while the parent sees the child's identifier. That single difference is how the code chooses which branch to run.

The kernel tracks the relationship in each process's task structure. The user-space view is available through `/proc/<pid>/stat`, where field four is the parent identifier, and through `/proc/<pid>/status`, where the `PPid` line carries the same value. Tools such as `ps` and `pstree` read this data and present it in different shapes.

When a parent exits before its children, the children become orphans. The kernel reparents them to PID 1 or to the nearest registered subreaper. This prevents a tree of dead parents from accumulating and ensures someone will eventually reap the children. The lab shows the parent field changing from the original root to `1` without the child running any new code.

```mermaid
flowchart TD
    A["PID 1 init"] --> B["root process"]
    B --> C["child c0"]
    B --> D["child c1"]
    C --> E["grandchild c0-c0"]
    C --> F["grandchild c0-c1"]
    D --> G["grandchild c1-c0"]
    D --> H["grandchild c1-c1"]
    I["root terminates"] --> J["children reparent to PID 1"]
```

## Security Analysis

Process trees are a core detection surface. Many benign tools spawn short-lived children, so an analyst learns the normal shape of a system before judging a strange one. A shell or office application spawning a scripting interpreter, a service spawning an unexpected network tool, or a process whose parent does not match its expected lineage can all be indicators of compromise.

Attackers can manipulate the tree. Process injection can make malicious code run inside a legitimate parent. Process masquerading can change the visible name so a listing looks harmless. Parent identifiers are therefore evidence, not proof. Stronger analysis combines the tree with command lines, executable paths, user context, network connections, and telemetry from tools such as Sysmon, which is covered in [[Sysmon-Process-Lab]].

Reparenting matters in investigations. A malicious process may deliberately kill its parent so that the child appears under PID 1 and loses its original lineage. An analyst who assumes the parent field never changes may draw the wrong conclusion. Timestamps and audit records help reconstruct what happened before the reparent.

## Verification

- Seven node lines appear in `tree-out.txt`.
- Each child identifier in the output matches the parent shown by `pstree`.
- The `ps` parent column agrees with `/proc/<pid>/stat` field four.
- After the root is killed, a surviving child shows a new parent identifier.
- After the remaining sleeps finish, `ps -eo pid,cmd | grep '[t]ree.py'` returns nothing.
- No core files or stray processes remain.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `pstree: command not found` | `psmisc` not installed | Install it inside the VM with `sudo apt install psmisc` |
| Only the root process appears | Program exited before inspection | Keep the `time.sleep(45)` call in the leaf nodes |
| `awk` cannot open `/proc/<pid>/stat` | The leaf already exited | Choose a leaf with a larger sleep or inspect sooner |
| `PPid` shows `1` immediately | The parent root already finished | Reduce the delay before the first inspection |
| Many unrelated `python3` lines in `ps` | Filter is too broad | Use the `[t]ree.py` pattern and the captured root identifier |
| `Permission denied` reading `/proc` | Wrong user or a restricted container | Run inside the VM as the same user that started the tree |

## Cleanup

1. Confirm no lab processes remain with `pgrep -af tree.py`.
2. If any remain, terminate only those identifiers with `kill <pid>`.
3. Remove the directory: `rm -rf ~/oslabs/process-tree`.
4. Shut down the VM and restore the `proctree-clean` snapshot.

## Review Questions

1. What does `fork` return in the child and in the parent?
2. Where in `/proc` can you find a process's parent identifier?
3. Why are orphaned children reparented instead of left with a dead parent?
4. Give one benign and one suspicious reason for a shell to spawn a scripting interpreter.
5. How can process injection make a process tree misleading?
6. Why should an analyst record timestamps when interpreting a parent identifier?

## References

- [fork(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/fork.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [proc(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ps(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pstree(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/pstree.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Python os.fork documentation](https://docs.python.org/3/library/os.html#os.fork) — Python Software Foundation, Python 3.11+. Accessed 2026-11-25.
- [MITRE ATT&CK: Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Masquerading](https://attack.mitre.org/techniques/T1036/) — MITRE, current. Accessed 2026-11-25.
