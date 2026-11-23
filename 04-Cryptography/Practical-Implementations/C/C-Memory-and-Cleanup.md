---
title: "Lab: C Memory and Cleanup for Cryptographic Code"
aliases:
  - Secure Memory Handling in C
tags:
  - cryptography
  - c
  - openssl
  - lab
  - memory
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: C Memory and Cleanup for Cryptographic Code

> [!info]+ Key idea
>
> Cryptographic programs handle secrets that must not leak through memory reuse, compiler optimisation, error paths, or diagnostic output. This lab covers `OPENSSL_cleanse`, the OpenSSL secure heap, correct ownership of EVP objects, error-queue hygiene, and the sanitisers that catch the mistakes before an attacker does.

> [!warning]+ Cleanup is not a complete defence
>
> `OPENSSL_cleanse` overwrites a buffer; it cannot erase copies in swap files, CPU caches, core dumps, or memory saved by a hypervisor. Treat cleanup as one layer in a larger key-management strategy.

## Lab Title

Secret Hygiene in C: Cleansing, Secure Allocation, Ownership, and Sanitisers

## Objective

You will build a small program that allocates a secret buffer, enables OpenSSL's secure heap, copies and cleanses data, exercises all error paths, and runs cleanly under AddressSanitizer and Valgrind. You will explain which objects need cleansing, which need only freeing, and why `memset` is not a reliable substitute.

## Difficulty

Intermediate. You need pointers, `malloc`/`free`, and the EVP patterns from earlier C labs.

## Learning Outcomes

After completing this lab you will be able to:

- Use `OPENSSL_cleanse` correctly and explain why the compiler is unlikely to remove it.
- Enable and query OpenSSL's secure heap with `CRYPTO_secure_malloc_init` and `CRYPTO_secure_allocated`.
- Distinguish cleansing from freeing.
- Apply a single-exit cleanup pattern to a function with several failure points.
- Free EVP objects, BIGNUMs, and error state in the right order.
- Run a program under AddressSanitizer and Valgrind and interpret the reports.

## Prerequisites

- [[C-OpenSSL-Random-Bytes]] and [[C-OpenSSL-AES-GCM]] from this category.
- Basic C dynamic memory allocation.
- OpenSSL 3.x development headers.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile C with sanitisers | GCC 12+ / Clang 15+ |
| OpenSSL headers and libcrypto | Secure heap and cleansing | 3.x |
| Valgrind (optional) | Memory leak detection | 3.20+ |
| `pkg-config` | Link flags | 0.29+ |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/c/cleanup
cd ~/crypto-labs/c/cleanup
pkg-config --modversion openssl
valgrind --version
```

Valgrind is optional; install it with your package manager if available. The program writes no files.

## Initial State

Empty directory. You will create `cleanup_demo.c`. The scenario simulates loading a 32-byte symmetric key, using it in a hypothetical operation, and cleaning up on both success and failure.

## Step-by-Step Procedure

1. Enable the secure heap with `CRYPTO_secure_malloc_init` and check the return value.
2. Allocate a secret buffer with `OPENSSL_secure_malloc` and verify it is secure with `CRYPTO_secure_allocated`.
3. Fill it with `RAND_priv_bytes`.
4. Make a second ordinary `malloc` copy to demonstrate an unsafe copy.
5. Cleanse both buffers, then free them using the matching deallocation functions.
6. Add a failure path and route all exits through a single `cleanup` label.
7. Compile with sanitisers and run; then run under Valgrind if available.

## Commands and Code

Save as `cleanup_demo.c`:

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <openssl/crypto.h>
#include <openssl/rand.h>
#include <openssl/err.h>

#define KEY_LEN 32

static int load_key(uint8_t **out)
{
    uint8_t *key = OPENSSL_secure_malloc(KEY_LEN);
    if (key == NULL) {
        ERR_print_errors_fp(stderr);
        return 0;
    }
    if (RAND_priv_bytes(key, KEY_LEN) != 1) {
        ERR_print_errors_fp(stderr);
        OPENSSL_secure_clear_free(key, KEY_LEN);
        return 0;
    }
    *out = key;
    return 1;
}

int main(void)
{
    uint8_t *key = NULL;
    uint8_t *copy = NULL;
    int status = 1;

    if (CRYPTO_secure_malloc_init(32768, 16) != 1) {
        fprintf(stderr, "secure heap unavailable\n");
        goto cleanup;
    }
    if (CRYPTO_secure_malloc_initialized() != 1) {
        fprintf(stderr, "secure heap not initialised\n");
        goto cleanup;
    }

    if (!load_key(&key)) goto cleanup;
    printf("key allocated in secure heap: %s\n",
           CRYPTO_secure_allocated(key) ? "yes" : "no");

    /* Deliberately unsafe copy: this is what a careless strdup would do. */
    copy = malloc(KEY_LEN);
    if (copy == NULL) goto cleanup;
    memcpy(copy, key, KEY_LEN);
    printf("copy allocated in secure heap: %s\n",
           CRYPTO_secure_allocated(copy) ? "yes" : "no");

    printf("key and copy are separate buffers at distinct addresses\n");
    status = 0;

cleanup:
    if (key != NULL) {
        OPENSSL_cleanse(key, KEY_LEN);
        OPENSSL_secure_free(key);
    }
    if (copy != NULL) {
        OPENSSL_cleanse(copy, KEY_LEN);
        free(copy);
    }
    ERR_clear_error();
    CRYPTO_secure_malloc_done();
    return status;
}
```

Include `<string.h>` for `memcpy`. Compile normally and with sanitisers:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 cleanup_demo.c -o cleanup_demo \
    $(pkg-config --cflags --libs openssl)
gcc -std=c11 -Wall -Wextra -g -O1 -fsanitize=address,undefined cleanup_demo.c \
    -o cleanup_demo_asan $(pkg-config --cflags --libs openssl)
./cleanup_demo
./cleanup_demo_asan
valgrind --leak-check=full --show-leak-kinds=all ./cleanup_demo
```

The `-g` flag embeds debugging symbols so reports include line numbers. `-O1` keeps optimisation low enough for readable reports while still allowing the program to run. AddressSanitizer detects out-of-bounds access and use-after-free; UndefinedBehaviorSanitizer detects undefined behaviour such as misaligned access or invalid shifts.

## Expected Output

Illustrative output:

```text
key allocated in secure heap: yes
copy allocated in secure heap: no
key and copy are separate buffers at distinct addresses
```

Sanitiser and Valgrind runs should end with no errors and no definite leaks. If Valgrind reports "still reachable" memory from OpenSSL's internal one-time initialisation, that is usually benign; focus on "definitely lost" and "indirectly lost" blocks.

## Technical Explanation

`OPENSSL_cleanse` writes over a buffer using a method that the compiler is discouraged from optimising away. A plain `memset(ptr, 0, len)` immediately before `free` can be removed by an optimising compiler because the write has no observable effect on program output. OpenSSL's function is built to avoid that transformation.

The secure heap is a preallocated region of locked or protected memory used for small sensitive allocations. `CRYPTO_secure_malloc_init` takes a heap size in bytes and an alignment; here 32 KiB with 16-byte alignment. `CRYPTO_secure_allocated` reports whether a pointer belongs to that heap. It returns 1 for the `OPENSSL_secure_malloc` buffer and 0 for the ordinary `malloc` copy, which demonstrates that copying a secret silently loses the protection.

On failure inside `load_key`, the function immediately calls `OPENSSL_secure_clear_free`, which combines cleansing and deallocation. On success it returns the pointer, and `main` cleanses and frees through the single exit label. Every path therefore cleanses exactly once. This pattern scales better than repeating cleanup code in each `if` block.

`ERR_clear_error` removes stale entries from OpenSSL's thread-local error queue. Leaving them behind can cause a later unrelated failure to report the wrong reason. `CRYPTO_secure_malloc_done` releases the secure heap and should be called after all secure allocations are freed.

## Mathematical Explanation

Cleansing overwrites $n$ bytes with a fixed pattern. From an information-theoretic point of view, a buffer of $n$ bytes that previously held a uniform random key had $n$ bytes of entropy. After cleansing with a deterministic pattern, an observer with access to that memory sees zero uncertainty about its contents. The entropy has been removed from that location.

The limitation is that entropy may have been copied elsewhere. If the key was passed through a function that made a temporary copy, a register, or a kernel buffer, those copies are outside the cleansed buffer. This is why secure allocation, careful API design, and limiting the lifetime of secrets matter as much as the final overwrite.

The secure heap uses guard pages and allocation metadata to reduce exposure. It does not make memory unreadable to a process with sufficient privileges, and it cannot prevent core dumps unless the platform is configured to disable them for the process.

## Security Analysis

The main memory-related threats are use-after-free, double-free, buffer overflow, uninitialised reads, and secrets remaining in freed memory. Sanitisers catch the first four. Cleansing addresses the last one partially.

Compiler behaviour matters. Secrets held in local variables may be stored in registers or spilled to the stack; `OPENSSL_cleanse` on a local buffer helps but cannot cover register copies. Optimising compilers may also duplicate secret-dependent values. For very high assurance, use hardware-backed key storage where the key never enters application memory.

In C, error paths are where cleanup is most often forgotten. A function with five early returns has five chances to leak or skip cleansing. The single-exit pattern shown here reduces that to one. It is worth the small extra indentation cost in cryptographic code.

### What sanitizers do not catch

AddressSanitizer and Valgrind are excellent at memory-safety bugs, but neither proves that a secret was erased. They do not detect a key copied into a temporary buffer that was never cleansed, a key printed by accident to a log, or a secret value still sitting in a CPU register after the function returned. They also cannot help with core dumps: if the operating system writes a core file after a crash, the key bytes may be inside it even though your code called `OPENSSL_cleanse` correctly.

The secure heap reduces exposure for small allocations but has limits. It is a fixed-size region, so large allocations fall back to ordinary memory. It does not make memory unreadable to a debugger attached to the same process, and it cannot protect secrets that cross into kernel buffers during system calls. Treat it as one layer, not a boundary.

One more detail matters for multithreaded programs: OpenSSL's error queue is thread-local. Calling `ERR_clear_error` clears only the calling thread's queue. A worker thread that leaves stale errors will misreport its next failure even after the main thread cleans up. Clear the queue in the same thread that produced the error, and print it immediately after the failing call.

## Verification

Verify the following:

- The secure heap reports enabled and the key is in it.
- The ordinary copy is reported as not in the secure heap.
- Both sanitiser and Valgrind runs complete without errors.
- Adding a deliberate `free(key); printf("%02X", key[0]);` line causes AddressSanitizer to report a use-after-free; remove it afterwards.
- Removing `ERR_clear_error` does not change output, but leaving stale errors can confuse later diagnostics in a larger program.

## Common Errors

- Calling `free` on a pointer from `OPENSSL_secure_malloc`, or `OPENSSL_secure_free` on an ordinary `malloc` pointer. Use the matching allocator and deallocator.
- Using `memset` for secret cleansing and assuming it will survive optimisation.
- Forgetting to initialise the secure heap before allocating from it.
- Freeing an EVP object with `free` instead of `EVP_PKEY_free` or `EVP_CIPHER_CTX_free`.
- Printing error queues from multiple threads without understanding that the queue is thread-local.

## Troubleshooting

If `CRYPTO_secure_malloc_init` fails, check whether another part of the program already initialised the secure heap with different parameters, or whether the platform cannot lock memory. The error queue usually states the reason.

If Valgrind reports leaks inside OpenSSL one-time initialisation, they are typically intentional static allocations. Confirm that no leaks point to your own source lines.

If AddressSanitizer reports a leak at `cleanup`, check that every early exit jumps through the label and that all pointers are set to NULL after freeing.

## Cleanup

```bash
rm -f cleanup_demo cleanup_demo_asan
```

No files were created. The program cleansed its secret buffers before exiting.

## Knowledge Check

1. Why is `memset` unreliable for secret cleansing?
2. What does `CRYPTO_secure_allocated` tell you?
3. Why does copying a key into an ordinary buffer lose protection?
4. What is the purpose of `ERR_clear_error`?
5. Which classes of bug do AddressSanitizer and Valgrind catch, and what do they miss?

## References

- [OPENSSL_cleanse manual page](https://docs.openssl.org/3.0/man3/OPENSSL_cleanse/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [CRYPTO_secure_malloc_init manual page](https://docs.openssl.org/3.0/man3/CRYPTO_secure_malloc_init/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [ERR_clear_error manual page](https://docs.openssl.org/3.0/man3/ERR_clear_error/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [AddressSanitizer documentation](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project, current. Accessed 2026-11-24.
- [Valgrind manual](https://valgrind.org/docs/manual/mc-manual.html) — Valgrind Developers, current. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Key destruction and lifecycle](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — NIST, 2020. Accessed 2026-11-24.
