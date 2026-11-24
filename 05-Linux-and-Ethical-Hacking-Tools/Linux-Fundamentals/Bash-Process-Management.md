---
title: Bash Process Management
aliases:
  - Shell Jobs
  - Background Processes
tags:
  - bash
  - scripting
  - processes
  - concurrency
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Process Management

> [!info]+ Key idea
> Bash starts commands as child processes and can run several at once in the background. Managing those children with `wait` and limiting their number is what turns a slow serial script into a fast, controlled parallel one without overwhelming the host.

## 1. Fundamentals: processes and jobs

A process is an instance of a running program. Each process has a process ID, abbreviated PID, and a parent process ID, abbreviated PPID. When a shell runs an external command, it creates a child process with `fork` and then loads the new program with `exec`, as described in [[Bash-Script-Structure]].

By default a command runs in the foreground: the shell waits for it to finish before accepting another command. Placing `&` at the end of a command runs it in the background, so the shell returns immediately:

```bash
sleep 30 &
printf 'started background job %d\n' "$!"
```

The special parameter `$!` holds the PID of the most recently started background job. Saving it lets you check or control that job later.

A job is a shell's name for a pipeline or background command. The `jobs` command lists active jobs for the current shell, showing a job number and state such as Running or Stopped. `fg` brings a job to the foreground and `bg` resumes a stopped job in the background. These commands are interactive conveniences; scripts usually use `$!` and `wait`.

The `wait` command pauses until a background job completes and returns that job's exit status:

```bash
sleep 5 &
pid=$!
if wait "$pid"; then
    printf 'job %d succeeded\n' "$pid"
else
    printf 'job %d failed\n' "$pid" >&2
fi
```

Without arguments, `wait` waits for all background children. Collecting each status explicitly is better when the script must react to individual failures. Exit statuses are covered in [[Bash-Exit-Status]].

## 2. Technical internals: subshells, groups, and process trees

A subshell is a child copy of the shell. Commands inside `( ... )` run in a subshell, as do pipelines and command substitutions. Variables changed in a subshell do not affect the parent, which is the subshell trap described in [[Bash-Loops]].

Background jobs are separate processes whose standard input is redirected from `/dev/null` by default in non-interactive shells. This means a background command that tries to read input fails immediately rather than blocking forever. A script that needs to feed a background job must redirect explicitly.

Processes form a tree. A script that starts five children becomes their parent. If the script exits before its children finish, those children are reparented to the init process. They continue running and their output may appear after the script has finished, which is confusing. Always `wait` for children before exiting.

A zombie process is one that has exited but whose parent has not yet called `wait` to collect its status. A script that starts many background jobs without waiting leaves zombies until it exits. Under a long-running script, this consumes process table entries. `wait` reaps them promptly.

Process groups are sets of related processes used for signal delivery. When you press Ctrl-C in an interactive shell, the terminal sends SIGINT to the foreground process group, which includes the shell's current pipeline. Background jobs started by a script are in the same process group unless job control is enabled, which is why a signal to the script may reach its children too. Signals are covered in [[Bash-Signal-Handling]].

## 3. Security analysis

Unbounded parallelism is a resource risk. A loop that starts one background job per item in a large file can create thousands of processes, exhausting memory and file descriptors. The system may slow down or kill jobs. Limit concurrency with a counter and `wait`, as in the script below, or use `xargs -P` with a fixed parallelism.

Background jobs that inherit sensitive environment variables pass them to child processes. Since every child receives a copy of the environment, a job that runs a third-party tool could expose a token. Unset secrets before starting background work and pass only what is needed.

Orphaned background jobs are a persistence concern. A script that starts a long-running listener with `&` and exits leaves a process running without a clear owner. In a security context that resembles unauthorised persistence. Every background process should have a documented purpose, a log file, and a termination path.

Finally, background output can interleave. Two children writing to the same report produce mixed lines. Give each job its own output file and merge after `wait`, or use a lock as described in [[Bash-File-Handling]].

> [!warning]+ Authorized lab only
> The parallel script below reads local files. Run it only on a host you own or are authorized to audit. Do not use parallel execution to scan remote systems outside your lab ranges.

## 4. Practical: a bounded parallel file check

This script checks a list of files for a marker string using several background workers, but never more than a configured maximum. It collects each worker's status and reports failures. It is complete and runnable.

```bash
#!/usr/bin/env bash
# parallel_scan.sh - scan files with bounded background workers
# Version 1.0 - 2026-11-25
# Usage: ./parallel_scan.sh PATTERN FILE...
# Run only on files you are authorized to inspect.

set -euo pipefail

MAX_JOBS=4
GREP_CMD="$(command -v grep)"
pattern="${1:?usage: parallel_scan.sh PATTERN FILE...}"
shift

declare -a pids=()
declare -a names=()
declare -a statuses=()

scan_one() {
    local pat="$1"
    local file="$2"
    if "$GREP_CMD" -q -- "$pat" "$file"; then
        printf 'MATCH  %s\n' "$file"
    else
        printf 'CLEAN  %s\n' "$file"
    fi
}

wait_for_slot() {
    while (( ${#pids[@]} >= MAX_JOBS )); do
        local idx i status
        idx=0
        status=0
        for i in "${!pids[@]}"; do
            if ! kill -0 "${pids[$i]}" 2>/dev/null; then
                idx="$i"
                status=1
                break
            fi
        done
        if (( status == 1 )); then
            if wait "${pids[$idx]}"; then
                statuses[$idx]=0
            else
                statuses[$idx]=1
            fi
            unset 'pids[$idx]'
            unset 'names[$idx]'
        else
            sleep 0.1
        fi
    done
}

main() {
    local file
    for file in "$@"; do
        wait_for_slot
        scan_one "$pattern" "$file" &
        pids+=("$!")
        names+=("$file")
    done

    local pid status i
    for i in "${!pids[@]}"; do
        pid="${pids[$i]}"
        if wait "$pid"; then
            status=0
        else
            status=1
        fi
        statuses[$i]="$status"
    done

    local failures=0
    for i in "${!statuses[@]}"; do
        if (( statuses[$i] != 0 )); then
            printf 'FAILED %s\n' "${names[$i]}" >&2
            failures=$((failures + 1))
        fi
    done
    printf 'Completed with %d failure(s)\n' "$failures" >&2
}

main "$@"
exit 0
```

### 4.1 Line-by-line explanation

Line 7 enables strict mode. Line 9 sets the maximum concurrent workers to four. Line 10 resolves `grep` to an absolute path. Lines 11 and 12 take the pattern from the first argument using `${1:?}` so a missing pattern fails clearly, then shift it away, leaving the filenames.

Lines 14 to 16 declare three indexed arrays: one for worker PIDs, one for names, and one for statuses. Arrays are covered in [[Bash-Arrays]].

Lines 18 to 26 define `scan_one`. It runs `grep -q -- "$pat" "$file"`. The `-q` flag produces no output and returns a status, and `--` prevents a file name beginning with a dash being treated as an option. It prints a labelled result line.

Lines 28 to 49 define `wait_for_slot`. While the PID array has reached the maximum, the function looks for a finished worker. `kill -0 PID` sends no signal but checks whether the process exists; it returns success if the PID is alive. When a worker has finished, `wait` collects its status and the arrays are updated with `unset`, leaving a sparse array. The `sleep 0.1` prevents a tight polling loop from consuming CPU when all workers are still running.

Lines 51 to 75 define `main`. Lines 53 to 58 loop over files: first wait for a free slot, then start `scan_one` in the background and record its PID and filename. Lines 61 to 68 wait for all remaining workers and store their statuses. Lines 70 to 75 count and report failures on standard error.

Lines 77 and 78 call `main` and exit zero. Note that the script reports failures but does not propagate a non-zero status for them; a production version should exit with the failure count.

### 4.2 Illustrative output

This output is illustrative from a lab directory of text files.

```text
$ ./parallel_scan.sh "failed password" auth1.log auth2.log auth3.log
MATCH  auth1.log
CLEAN  auth2.log
MATCH  auth3.log
Completed with 0 failure(s)
```

### 4.3 Verification

Run the same search serially with `grep -l -- "failed password" auth*.log` and compare the MATCH lines. They should agree. Differences indicate a parsing or quoting error in the script.

## 5. Advanced practice

The `nohup` command runs a program immune to hangup signals, redirecting output to `nohup.out` when the terminal closes. Combined with `&`, it starts a process that survives shell exit:

```bash
nohup long_task.sh > /var/tmp/long_task.log 2>&1 &
```

`disown` removes a job from the shell's job table, preventing the shell from sending it a hangup signal on exit. In scripts, prefer explicit `wait` over `disown` so lifecycle stays visible.

The `coproc` keyword starts a coprocess with two dedicated descriptors for two-way communication:

```bash
coproc SCANNER { while IFS= read -r line; do printf 'got %s\n' "$line"; done; }
printf 'hello\n' >&"${SCANNER[1]}"
IFS= read -r reply <&"${SCANNER[0]}"
```

Coprocesses are powerful but rarely needed for audit scripts. Temporary files are simpler to reason about.

For CPU-bound work across many files, `xargs -P 4` provides bounded parallelism with less code than the worker array above. For tasks with distinct per-item logic, the explicit PID tracking shown here is clearer.

## 6. Common mistakes

Starting a background job and exiting without `wait` leaves it running after the script finishes. Its output may appear later and confuse the operator.

Using `$?` immediately after starting a background job reads the status of the shell's fork, not the job's eventual status. Use `wait "$pid"`.

Assuming `jobs` works in a non-interactive script is unreliable; job control is usually disabled. Track PIDs with `$!` instead.

Starting more workers than the system can handle causes thrashing. Bound concurrency as the script does.

Writing all workers to the same output file interleaves lines. Use one file per worker and merge after `wait`.

## 7. Process states and lifecycle

A process moves through a small set of states during its life. Understanding them makes process listings and wait statuses easier to interpret.

| State | Name | Meaning |
|---|---|---|
| R | Running | Executing or ready to execute |
| S | Sleeping | Waiting for an event such as input or a timer |
| D | Uninterruptible sleep | Waiting on I/O, cannot be killed until it returns |
| T | Stopped | Paused by a signal or job control |
| Z | Zombie | Exited, but parent has not collected its status |

A sleeping process is normal; most processes spend most of their time in state S. A process in state D usually indicates slow storage or a network filesystem. A process in state Z is not consuming CPU but occupies a process table slot. A script that starts many children without `wait` creates zombies, as described in section 2.

The `ps` command displays these states. `ps -eo pid,ppid,stat,comm` prints PID, parent PID, state, and command name for every process. The `stat` column may include extra flags such as `<` for high priority or `s` for a session leader. A leading `Z` identifies a zombie.

A process becomes a zombie when it exits and its parent has not yet reaped it. Bash automatically reaps its own children when they finish, but a script that continues doing other work without calling `wait` delays that. Calling `wait` for each PID, as the parallel script does, reaps them promptly.

The process tree can be inspected with `ps -e -o pid,ppid,cmd --forest`, which indents children under parents. This is useful when investigating an unexpected background process: its parent reveals which script started it. On a lab host, `pstree -p` shows the same hierarchy with PIDs.

### Job control in practice

In an interactive shell, `jobs` lists jobs with job numbers such as `[1]`. Prefixing a number with a percent sign refers to it: `fg %1` brings job 1 to the foreground and `bg %1` resumes it in the background. `kill %1` signals it. These forms are convenient at the terminal but unreliable in scripts, where job control is normally disabled. Track `$!` instead.

A stopped process can be resumed with the `CONT` signal and paused with `STOP`:

```bash
kill -STOP "$pid"
kill -CONT "$pid"
```

SIGSTOP cannot be caught, so a stopped process always pauses. SIGCONT resumes it. This is useful in a controlled lab when you need to freeze a process briefly to inspect its state.

To terminate a whole script including its children, send a signal to the process group using a negative PID. If the script's PID is 4242, `kill -TERM -4242` signals every member of its group. Use this with care: on an interactive shell it can also signal the shell itself if the group is shared. In scripts, tracking and terminating child PIDs explicitly is safer.

### Verifying background behaviour

Run the parallel scan script from section 4 on three small files, then run `ps -eo pid,ppid,stat,comm | grep scan_one`. During execution you should see several worker processes whose parent is the script. After completion, none should remain. This verifies that the script waits for all children and leaves no zombies or orphans.

## 9. Verifying process inventories

When a script reports on processes, verify it against the system's own tools. Run `ps -eo pid=,comm=` and compare the PID count with the script's total. Small differences are expected because processes start and stop continuously. A large difference usually means the script skipped numbered directories in `/proc` or failed to read a `comm` file.

To investigate a specific process, read the files in its `/proc/PID` directory directly:

```bash
pid=1
printf 'name: %s\n' "$(< /proc/$pid/comm)"
tr '\0' ' ' < "/proc/$pid/cmdline"
awk '/^State:/ {print $2}' "/proc/$pid/status"
```

Line 2 reads the process name. Line 3 converts NUL-separated arguments into a readable command line. Line 4 extracts the state. These are the same sources used by the process inventory script in section 4, and reading them manually is a reliable way to confirm its parsing.

Remember that `/proc` is a view of live kernel state, not a static file. Two reads taken moments apart can differ. Record a timestamp with every inventory so later comparisons are meaningful, as demonstrated in [[Bash-Security-Scripts]].

## References

- [GNU Bash Manual, "Job Control"](https://www.gnu.org/software/bash/manual/bash.html#Job-Control) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "The Wait Builtin"](https://www.gnu.org/software/bash/manual/bash.html#index-wait) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`fork(2)` and `execve(2)` man pages](https://man7.org/linux/man-pages/man2/fork.2.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [`kill(1)` man page](https://man7.org/linux/man-pages/man1/kill.1.html) - GNU Coreutils, current. Accessed 2026-11-25.
- [`nohup(1)` man page](https://man7.org/linux/man-pages/man1/nohup.1.html) - GNU Coreutils, current. Accessed 2026-11-25.
- [`xargs(1)` man page](https://man7.org/linux/man-pages/man1/xargs.1.html) - GNU Findutils, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Job Control"](https://tldp.org/LDP/abs/html/jobcontrol.html) - Mendel Cooper, current. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2154: var is referenced but not assigned"](https://www.shellcheck.net/wiki/SC2154) - ShellCheck contributors, current. Accessed 2026-11-25.
