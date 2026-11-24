---
title: Threads
aliases:
  - Linux threads
  - threads vs processes
tags:
  - linux
  - processes
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Threads

> [!info]+ Key idea
>
> A thread is a schedulable unit of execution inside a process. Linux threads share an address space and most resources but have separate registers, stacks, and scheduling state, and are created with the clone system call.

## What a thread is

A process provides resources: an address space, open files, signal handlers, and credentials. A thread is a stream of execution that uses those resources. Every process has at least one thread, called the main thread. Multiple threads in one process can run concurrently, each following its own path through the program while sharing the same memory and file descriptors.

Sharing memory makes threads fast to create and efficient for parallel work, but it introduces a central challenge: threads can read and write the same data at the same time, so programs must coordinate access with locks and other synchronisation primitives. A bug in that coordination produces a data race, which can corrupt state or cause unpredictable behaviour.

> [!note]+ The Linux view
>
> Linux does not have a separate thread abstraction in the kernel. Processes and threads are both represented by the same `task_struct`. The difference is decided by the flags passed to `clone`, which determine which resources the new task shares with its parent. This elegant design is worth remembering because it explains many Linux behaviours.

## Why threads exist

Threads solve two problems. First, they let a program remain responsive while doing slow work, such as a graphical interface that keeps drawing while a file downloads. Second, they let a program use multiple CPU cores for compute-heavy work. Without threads, a program that blocks on one operation would stop all its work, and parallelism would require multiple processes with duplicated memory.

The cost is complexity. Shared memory means a mistake in one thread can affect all others, and debugging concurrent programs is harder than debugging sequential ones.

## Process versus thread

| Property | Process | Thread |
|---|---|---|
| Address space | Separate | Shared with sibling threads |
| Open files and descriptors | Separate copy at fork | Shared |
| Registers and stack | Separate | Separate |
| Scheduling | Schedulable | Schedulable |
| Identifier | Has a PID | Has a TID |
| Signal handling | Process level, delivered to a thread | Per-thread masks possible |
| Creation call | fork or clone with few shared resources | clone with sharing flags or pthread_create |

From the scheduler's point of view, both are tasks. The distinction is which resources they share.

## Creation through clone

The `clone` system call takes flags that specify exactly what the new task shares. On x86-64 it is number 56, and its extensible successor `clone3` is 435. The POSIX threads library, called pthreads, calls `clone` with flags that request sharing of memory, file descriptors, signal handlers, and filesystem information, while giving each thread its own stack and registers.

Common flags include `CLONE_VM` to share the address space, `CLONE_FS` to share filesystem information, `CLONE_FILES` to share open files, `CLONE_SIGHAND` to share signal handlers, `CLONE_THREAD` to place the new task in the same thread group, and `CLONE_NEWNS` or related flags to create a namespace. The combination of flags explains how containers are built from the same primitive.

```c
#define _GNU_SOURCE
#include <sched.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

static int child_function(void *arg) {
    (void)arg;
    printf("child thread: tid=%ld pid=%ld\n", (long)gettid(), (long)getpid());
    return 0;
}

int main(void) {
    char stack[65536];
    int flags = CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD;
    int tid = clone(child_function, stack + sizeof(stack), flags, NULL);
    if (tid < 0) { perror("clone"); return 1; }
    printf("parent thread: tid=%ld pid=%ld child tid=%d\n",
           (long)gettid(), (long)getpid(), tid);
    sleep(1);
    return 0;
}
```

This educational example uses `clone` directly to create a thread-like task that shares memory, files, and signals, and belongs to the same thread group. It allocates a stack for the child because the child must have its own stack. Note that `getpid()` returns the same value in both threads because they are in one thread group, while `gettid()` differs. In real programs, use the pthreads library rather than calling `clone` by hand; this example only exposes the mechanism. Compile with `gcc -pthread clone_demo.c -o clone_demo`.

> [!warning]+ Educational code
>
> The direct `clone` example is for learning, not production. Pthreads handles stack allocation, cancellation, and cleanup correctly. Use it in real programs.

## Observing threads

```bash
# List threads of a process with the shell's own process as an example
ps -L -p $$ -o pid,tid,ppid,stat,comm

# Show thread count from procfs
grep -i threads /proc/$$/status
cat /proc/$$/task | tr ' ' '\n' | head -n 10

# Show threads of a named process
pgrep -f systemd | head -n 1 | xargs -I{} ps -L -p {} -o pid,tid,stat,comm | head -n 10
```

The `ps -L` option lists lightweight processes, which is Linux's older term for threads. Each row has a thread identifier. Reading `/proc/PID/status` shows the `Threads` field, and `/proc/PID/task` is a directory with one subdirectory per thread. These are live views generated by the kernel.

> [!warning]+ Illustrative output
>
> Thread identifiers and counts differ between processes and machines. Record real output from your lab. Do not reproduce invented numbers in a report.

## Concurrency problems

Because threads share memory, two threads that increment the same variable can interfere: both read the same value and both write back the same result, losing an increment. Synchronisation tools include mutexes, which allow one thread at a time into a section, semaphores, condition variables, and atomic operations. The kernel supports these with the `futex` system call, number 202 on x86-64, which provides a fast user-space path and only enters the kernel when contention occurs.

Deadlock occurs when threads each hold a resource the other needs. Livelock occurs when threads keep changing state without making progress. Both are logic errors, not kernel failures, and both are common in concurrent software.

## Security analysis

Threads matter in security for several reasons. A compromise of one thread is a compromise of the whole process, because all threads share memory. Exploits often target race conditions, where an attacker exploits the gap between a check and a use of shared state, known as a time-of-check to time-of-use bug. Security tools that monitor process behaviour must account for threads: an event from one thread appears under the same process identity.

Defensive practices include least privilege at the process level, careful review of shared-memory code, and using separate processes with restricted shared state when isolation matters more than speed. Browsers, for example, separate site processes partly to limit the damage a compromised thread can do.

## Advanced topics

Thread pools reuse a fixed set of worker threads to avoid creation overhead. Affinity controls which CPU a thread may run on and is set with `sched_setaffinity`. Real-time scheduling policies give a thread priority over normal work. The `tgkill` call, number 234 on x86-64, sends a signal to a specific thread, which is how runtimes implement thread-directed signals. Tracing tools such as `perf` can attribute CPU time per thread.

## Common misconceptions

A common misconception is that threads have separate address spaces. Another is that a multi-threaded process always runs on multiple cores; scheduling decides where threads run, and a single-core system interleaves them. A third is that threads are always faster; synchronisation overhead can make them slower than a simpler sequential design.

## Related notes

See [[Processes]], [[Process-Scheduling]], [[Process-States]], [[Inter-Process-Communication]], [[Signals-Linux]], and [[System-Calls]].

## Pthreads in practice

Real applications use the POSIX threads library rather than calling `clone` directly. The library manages stacks, scheduling attributes, synchronisation objects, and cleanup. A small program illustrates the model.

```c
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

static void *worker(void *arg) {
    long id = (long)arg;
    printf("worker %ld: tid=%ld pid=%ld\n", id, (long)pthread_self(), (long)getpid());
    return NULL;
}

int main(void) {
    pthread_t threads[3];
    for (long i = 0; i < 3; i++) {
        if (pthread_create(&threads[i], NULL, worker, (void *)i) != 0) return 1;
    }
    for (int i = 0; i < 3; i++) pthread_join(threads[i], NULL);
    printf("main: done, pid=%ld\n", (long)getpid());
    return 0;
}
```

`pthread_create` starts a new thread and returns a handle. `pthread_join` waits for that thread to finish, analogous to `waitpid` for processes. All threads report the same process identifier because they belong to one thread group, but each has a distinct thread identifier from `pthread_self`. Compile with `gcc -pthread threads_demo.c -o threads_demo`. Observe the output in a lab; the order of the three worker lines depends on scheduling.

> [!note]+ Educational code
>
> This example is intentionally small. Production threaded code needs careful error handling, lifetime management, and synchronisation.

## Synchronisation primitives

Threads coordinate with mutexes, condition variables, read-write locks, and semaphores. A mutex allows one thread at a time into a critical section. A condition variable lets a thread wait until a state changes, avoiding busy waiting. A read-write lock allows many readers or one writer. Semaphores count resources.

```c
#include <pthread.h>
#include <stdio.h>

static pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
static int counter = 0;

static void *increment(void *unused) {
    (void)unused;
    for (int i = 0; i < 100000; i++) {
        pthread_mutex_lock(&lock);
        counter++;
        pthread_mutex_unlock(&lock);
    }
    return NULL;
}

int main(void) {
    pthread_t a, b;
    pthread_create(&a, NULL, increment, NULL);
    pthread_create(&b, NULL, increment, NULL);
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    printf("counter=%d\n", counter);
    return 0;
}
```

Without the mutex, two threads updating `counter` would interleave and lose increments, so the final value would usually be less than 200000. With the mutex, the result is deterministic. Compile with `gcc -pthread mutex_demo.c -o mutex_demo`. This is the clearest demonstration of why synchronisation matters.

## Thread safety and signals

A function is thread-safe if it can be called by multiple threads concurrently without corruption. A function is reentrant if it can be interrupted and called again before the first call completes. These properties are related but distinct. Standard library functions such as `strtok` are not thread-safe because they use internal static state; a thread-safe variant exists with a different name. Signal handlers add another hazard: they run asynchronously on some thread, so they must use async-signal-safe functions only.

Thread-local storage gives each thread its own instance of a variable, declared with the `_Thread_local` keyword in modern C. This avoids sharing for state that is naturally per-thread, such as an error code.

## Security analysis continued

A compromised thread compromises the whole process because all threads share memory and credentials. There is no per-thread permission boundary in the ordinary model. This is why browsers use separate processes for different sites rather than separate threads: a compromise in one site's process cannot read another's memory.

Race conditions are a major vulnerability class. A time-of-check to time-of-use bug occurs when a program checks a property, then acts on it after another thread or process changed the situation. Kernel code is especially exposed because it serves many processes concurrently. Fixing races usually requires locking or using atomic operations, and the fix belongs in the shared code once rather than in each caller.

Detection of thread-related anomalies includes monitoring for unexpected thread counts in a process and for threads whose stacks contain executable code. Remediation for a malicious thread generally means terminating the whole process, because isolating one thread is not supported by the ordinary security model.

## Summary and study path

Linux implements threads and processes with the same kernel structure and distinguishes them through the flags passed to `clone`. Threads share memory and resources but have separate stacks, registers, and identifiers. The pthreads library provides portable creation and synchronisation, and correct programs must coordinate shared state. Continue with [[Processes]], [[Process-Scheduling]], [[Inter-Process-Communication]], and [[Signals-Linux]].

## Thread stacks, TLS and the clone flags again

Each thread needs its own stack because function calls and local variables must be independent. The pthreads library allocates these stacks by default, but a program can supply its own attributes with `pthread_attr_setstack`. The guard page at the end of a stack catches overflow: touching it faults instead of silently corrupting adjacent memory. Thread-local storage provides per-thread instances of variables, implemented with segments and a allocation scheme managed by the C library.

Returning to `clone`, the flags that make a new task a thread rather than a process are worth repeating because they show how the kernel models the distinction. `CLONE_VM` shares the address space, `CLONE_FILES` shares descriptors, `CLONE_FS` shares filesystem information, `CLONE_SIGHAND` shares handlers, and `CLONE_THREAD` places the task in the same thread group so signals and identifiers behave consistently. Omitting any one of these produces a task that is more process-like than thread-like.

```bash
# Show thread identifiers and stack-related mappings for a process
ps -L -p $$ -o pid,tid,stat,comm | head -n 10

# Look at stack mappings for the current process
grep -i 'stack' /proc/self/maps | head -n 10

# Show the thread identifier of the current shell
cat /proc/self/task 2>/dev/null | tr ' ' '\n' | head -n 5
```

The map output often shows stack regions for threads, marked with a stack label. Reading these alongside the thread list shows that the kernel treats each thread as a task with its own stack and state.

## Thread pools and performance

Creating a thread has a cost, so servers commonly create a pool of worker threads and hand them jobs from a queue. This avoids repeated creation and destruction. The pool size is a tuning decision: too few threads leave CPUs idle while work waits, and too many increase context switching and memory use. A common starting point is one worker per available core for CPU-bound work and more for I/O-bound work.

```bash
# Measure context switching as an indicator of thread overhead
cat /proc/stat | grep -E 'ctxt|processes' | head -n 3
pidstat -w -p $$ 1 3 2>/dev/null | tail -n 5 || true
```

`/proc/stat` reports total context switches since boot. `pidstat -w` samples voluntary and involuntary context switches for a process. A high rate with little useful work suggests too many runnable threads or heavy lock contention.

## Debugging threaded programs

Concurrency bugs are difficult because they depend on timing. Tools help make them visible. Threaded debuggers can inspect all threads, switch between them, and examine locks. Sanitizers such as ThreadSanitizer detect data races during testing by instrumenting memory accesses. Building a program with such a sanitizer is a worthwhile lab exercise because it makes an otherwise invisible bug concrete.

```bash
# Build a small threaded program with ThreadSanitizer if available
gcc -pthread -fsanitize=thread threads_demo.c -o threads_tsan 2>/dev/null || echo 'sanitizer unavailable'
./threads_tsan 2>&1 | head -n 15 || true
```

The sanitizer may not be installed in a minimal image; the fallback message handles that. When it works, it reports races with file and line information. Record such findings as evidence that a tool can verify behaviour rather than only assert it.

## Current status continued

Threads remain a fundamental programming model, and Linux's unified task implementation continues to serve them well. Modern runtimes in languages such as Go and Rust build their own scheduling on top of kernel threads, which is a natural extension of the ideas here. Continue with [[Processes]], [[Process-Scheduling]], [[Inter-Process-Communication]], and [[Signals-Linux]].

## References

- [clone(2) — Linux manual page](https://man7.org/linux/man-pages/man2/clone.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pthreads(7) — Linux manual page](https://man7.org/linux/man-pages/man7/pthreads.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [futex(2) — Linux manual page](https://man7.org/linux/man-pages/man2/futex.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [gettid(2) — Linux manual page](https://man7.org/linux/man-pages/man2/gettid.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ps(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [The Linux Programming Interface](https://man7.org/tlpi/) — Michael Kerrisk, current. Accessed 2026-11-25.
