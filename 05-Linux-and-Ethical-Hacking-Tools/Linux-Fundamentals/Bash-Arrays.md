---
title: Bash Arrays
aliases:
  - Bash Indexed Arrays
  - Associative Arrays
tags:
  - bash
  - scripting
  - arrays
  - data-structures
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Arrays

> [!info]+ Key idea
> A Bash array is one variable that holds many values, addressed either by a numeric index or by a named key. Arrays let a script keep related data together and avoid fragile text formats, but their expansion must be quoted carefully or the values will be split into separate words.

## 1. Fundamentals: what an array solves

A normal variable holds one string. When a script needs to remember a list of items, using one variable per item becomes unmanageable. An array is a single variable that stores an ordered collection of values. Bash supports two kinds.

An indexed array uses integer positions, starting at zero. It is the right choice when order matters, such as a list of files to check in sequence.

An associative array uses string keys instead of numbers, similar to a dictionary or hash map in other languages. It is the right choice for counting and lookup, such as counting how many accounts use each login shell.

Bash gained arrays in version 2.0, released in 1998, and associative arrays in version 4.0, released in 2009. Both are present in Bash 5.x on Ubuntu 24.04 and Kali 2025.x, so this note assumes they are available. Scripts meant for older systems or POSIX `sh` cannot use arrays and must fall back to temporary files or delimited strings.

Arrays matter in auditing because inventory work is naturally list-shaped. You collect a set of users, a set of ports, or a set of checksums, then iterate over them. An array keeps that set in memory with no temporary file and no parsing step.

## 2. Creating and using indexed arrays

The `declare` built-in creates an array explicitly. The `-a` flag means indexed array.

```bash
declare -a targets
targets=(192.168.56.10 192.168.56.11 192.168.56.12)
```

The parentheses form is called a compound assignment. Each space-separated word becomes one element. Quoting matters here too: an element containing a space must be quoted.

```bash
targets=("web server" "database server")
```

You can also assign individual elements by index:

```bash
targets[3]="backup host"
```

Reading one element uses the same index syntax:

```bash
printf '%s\n' "${targets[0]}"
```

Reading every element requires `${array[@]}` or `${array[*]}`. The `@` form expands to one quoted word per element when it is inside double quotes; the `*` form expands to a single word with elements joined by the first character of IFS. For almost all purposes use `@`:

```bash
for host in "${targets[@]}"; do
    printf 'Checking %s\n' "$host"
done
```

The length of an array is `${#array[@]}`, and the count of a single element's characters is `${#array[0]}`. These two forms are easy to confuse.

Bash indexed arrays are sparse. Assigning to index 100 creates element 100 without creating elements 1 to 99. Iterating with `${array[@]}` yields only the elements that exist. Iterating with a numeric `for ((i=0; i<${#array[@]}; i++))` loop assumes dense indexing and will fail on sparse arrays. Use `"${array[@]}"` unless you know the array is dense, or use `${!array[@]}` to obtain the list of assigned indices. Loops are covered in [[Bash-Loops]].

## 3. Associative arrays

An associative array is declared with `declare -A`. Keys are arbitrary strings.

```bash
declare -A shell_count
shell_count["/bin/bash"]=0
shell_count["/usr/sbin/nologin"]=0
```

Keys containing spaces or special characters should be quoted for clarity. Reading a value uses the key in place of an index:

```bash
printf '%s\n' "${shell_count["/bin/bash"]}"
```

To iterate over keys and values together, request the key list with `${!array[@]}`:

```bash
for shell in "${!shell_count[@]}"; do
    printf '%-24s %s\n' "$shell" "${shell_count[$shell]}"
done
```

Associative arrays are unordered. Bash does not guarantee that keys are returned in insertion order or sorted order. If output order matters, sort the keys first with an external command, for example `for shell in $(printf '%s\n' "${!shell_count[@]}" | sort); do`. Be aware that command substitution strips trailing newlines and unquoted substitution performs word splitting, so keys with spaces need a different approach such as a NUL-delimited loop.

> [!important]+ Associative array keys and `set -u`
> Reading a key that does not exist in an associative array under `set -u` produces an unbound variable error. Test with `${array[$key]+exists}` or initialise a default with `${array[$key]:-0}` before using the value.

## 4. Technical internals: how arrays are stored and expanded

Bash stores indexed arrays internally as a table indexed by integer, and associative arrays as a hash table keyed by string. A hash table is a data structure that maps a key to a value using a hashing function, giving fast lookup without scanning every entry. This is why associative arrays are efficient for counting.

When Bash expands `"${array[@]}"` inside double quotes, it produces one word per element. This is a special case in the expansion rules: the `@` parameter inside quotes is replicated rather than joined. Outside quotes, `"${array[@]}"` becomes `${array[@]}` without the protective quotes and each element is then subject to word splitting and pathname expansion. That is the source of most array bugs.

Appending to an array uses the `+=` operator:

```bash
targets+=(192.168.56.13)
```

For associative arrays, `+=` on a key appends to the existing string rather than replacing it, so use plain assignment when replacing a count.

Slicing extracts a range of indexed elements with `${array[@]:offset:length}`:

```bash
printf '%s\n' "${targets[@]:1:2}"
```

This prints elements at index 1 and 2. Slicing does not work on associative arrays because they have no numeric order.

Removing elements uses `unset`:

```bash
unset 'targets[2]'
```

The quotes prevent the shell from performing pathname expansion on the index. After `unset`, the index is gone, making the array sparse. Removing an entire array uses `unset targets`.

## 5. Security analysis

The main array security risk is untrusted data becoming array elements that are later used as commands or paths. An array does not sanitise its contents. If a script builds an array from user input and then runs `"${cmd_array[@]}"`, the first element becomes the command name and the rest become arguments. An attacker who controls the first element can choose which program runs. Treat array elements as data, never as trusted commands. Validate every element before use, as shown in [[Secure-Shell-Scripting]].

A second risk is command injection through array indices. An associative array key derived from user input can contain arbitrary text. If that key is later interpolated into a command line without quoting, the result may be interpreted as options or wildcards. Quote all key expansions: `"${shell_count[$key]}"`.

A third risk is memory exhaustion. A loop that appends to an array without a bound can grow until the shell is killed. When processing a file of unknown size, prefer streaming with `while read` as in [[Bash-Variables]] rather than loading everything into an array.

> [!warning]+ Authorized lab only
> The examples in this note reference private addresses in `192.168.56.0/24`. Use them only on a host-only lab network that you own. Do not substitute public addresses or systems you do not control.

## 6. Practical: a complete shell inventory script

This script reads `/etc/passwd` and counts accounts by login shell using an associative array. It is complete and runnable on Ubuntu 24.04 and Kali 2025.x.

```bash
#!/usr/bin/env bash
# shell_inventory.sh - count local accounts by login shell
# Version 1.0 - 2026-11-25
# Usage: ./shell_inventory.sh
# Only run on systems you own or are authorized to audit.

set -euo pipefail

PASSWD_FILE="/etc/passwd"

declare -A shell_count

main() {
    local line name shell
    while IFS=':' read -r name _ _ _ _ shell _; do
        if [[ -z "$shell" ]]; then
            shell="(empty)"
        fi
        shell_count["$shell"]=$(( ${shell_count["$shell"]:-0} + 1 ))
    done < "$PASSWD_FILE"

    printf '%-26s %s\n' "LOGIN SHELL" "ACCOUNTS"
    printf '%s\n' "------------------------------ --------"
    local key
    for key in "${!shell_count[@]}"; do
        printf '%-26s %s\n' "$key" "${shell_count[$key]}"
    done
}

main "$@"
exit 0
```

### 6.1 Line-by-line explanation

Line 7 enables strict mode. Line 9 stores the passwd path as a constant.

Line 11 declares `shell_count` as an associative array. It is declared at global scope so the counting loop and the printing loop share it.

Line 14 declares local variables for the loop. Line 15 reads `/etc/passwd` with `IFS=':'` and `read -r`, as in [[Bash-Variables]]. The seven fields are name, password, UID, GID, description, home, and shell. The script keeps only fields 1 and 7, using `_` placeholders for the rest. The trailing `_` after `shell` exists because a real passwd line has a seventh field; in practice passwd has exactly seven fields and the final `_` is harmless.

Lines 16 to 18 handle an empty shell field by substituting the label `(empty)`, so the key is never empty. An empty associative array key is invalid in Bash and would cause an error.

Line 19 is the counting step. `${shell_count["$shell"]:-0}` returns the current count, or zero if this shell has not been seen before. The `:-` operator supplies a default for an unset or empty value. One is added and the result is assigned back to the same key. The key is quoted inside the subscript so a shell path containing special characters is treated as a literal key.

Lines 21 and 22 print column headers. Line 23 declares `key` as local.

Line 24 iterates over `"${!shell_count[@]}"`, which expands to the list of keys, each as one quoted word. Line 25 prints each shell and its count using quoted array expansions.

Lines 28 and 29 call `main` and exit with status zero.

### 6.2 Illustrative output

This output is illustrative from a lab VM and will differ on your system.

```text
LOGIN SHELL                 ACCOUNTS
------------------------------ --------
/bin/bash                   2
/usr/sbin/nologin           7
/usr/bin/zsh                1
/bin/false                  1
```

### 6.3 Verification

Compare the sum of the ACCOUNTS column with `wc -l /etc/passwd`. They should be equal. If they are not, the passwd file may lack a final newline, which causes `read` to skip the last line.

## 7. Advanced practice

Arrays can be passed to functions only by expanding them into positional parameters, because Bash has no array reference type by value. The usual pattern is `my_function "${array[@]}"`, and inside the function `local -a items=("$@")`. This preserves element boundaries because of the quoted `@` expansion. Namerefs introduced in Bash 4.3 offer an alternative: `local -n arr_ref=array_name` inside the function creates a reference to the caller's array, but it couples the function to a specific variable name.

For large datasets, associative arrays use memory proportional to the number of unique keys. A count of ten million log entries with a thousand unique keys is fine; a count with ten million unique keys is not. Stream processing with `sort | uniq -c` is often faster and uses less memory for simple counting, but it creates external processes. The trade-off is discussed in [[Bash-Pipes]].

Arrays also support pattern-based removal of whole elements in Bash 4.4 and later with `${array[@]/pattern/replacement}` applied to each element, and element filtering with `${array[@]:#pattern}` in newer versions. Check your Bash version with `bash --version` before relying on these features.

## 8. Common mistakes

Using `${array[*]}` where `${array[@]}` is intended collapses all elements into one word. This is invisible until an element contains a space.

Forgetting to declare an associative array with `-A` causes Bash to treat keys as arithmetic expressions, producing confusing errors such as "invalid arithmetic operator" when a key is a shell path.

Iterating with a numeric index over a sparse array silently skips holes or reads unset elements. Use `"${array[@]}"` or `"${!array[@]}"` instead.

Writing `array[3]=value` when the array was not declared causes Bash to create an indexed array automatically. That is acceptable, but declaring explicitly documents intent and enables associative mode when needed.

## 9. Worked example: counting file types

This complete script walks a directory tree, counts file extensions with an associative array, and prints the most common types. It demonstrates array initialisation, key quoting, default values, and iteration over keys.

```bash
#!/usr/bin/env bash
# ext_inventory.sh - count file extensions under a directory
# Version 1.0 - 2026-11-25
# Usage: ./ext_inventory.sh [directory]
# Read-only audit of a directory you are authorized to inspect.

set -euo pipefail

ROOT="${1:-.}"
FIND_CMD="$(command -v find)"
declare -A ext_count

if [[ ! -d "$ROOT" ]]; then
    printf 'Error: not a directory: %s\n' "$ROOT" >&2
    exit 2
fi

while IFS= read -r -d '' path; do
    name="${path##*/}"
    if [[ "$name" == *.* && "$name" != .* ]]; then
        ext="${name##*.}"
    else
        ext="(none)"
    fi
    ext_count["$ext"]=$(( ${ext_count["$ext"]:-0} + 1 ))
done < <("$FIND_CMD" "$ROOT" -xdev -type f -print0)

printf '%-16s %s\n' "EXTENSION" "FILES"
printf '%s\n' "-------------------------"
for ext in "${!ext_count[@]}"; do
    printf '%-16s %s\n' "$ext" "${ext_count[$ext]}"
done
exit 0
```

Line 10 declares `ext_count` as an associative array. Line 16 reads NUL-delimited paths from `find`, so filenames with spaces or newlines remain intact. Line 17 extracts the basename with `${path##*/}`. Lines 18 to 21 classify the file: a name containing a dot that does not begin with a dot uses the text after the last dot as its extension; everything else is labelled `(none)`. Line 22 increments the count for that key, using `${ext_count["$ext"]:-0}` to handle a key that has not been seen before. Lines 26 to 28 iterate over the keys and print each count. Because associative arrays are unordered, the output order is not guaranteed; add `| sort` to the loop input if a stable order is needed.

### Illustrative output

This output is illustrative from a lab directory.

```text
EXTENSION        FILES
-------------------------
log              12
txt              7
conf             4
(none)           2
```

To verify, run `find . -type f | wc -l` and compare the sum of the FILES column.

## 10. Arrays versus temporary files

Arrays keep data in memory, which makes them fast, but that data disappears when the script exits. If results must survive for later comparison, write them to a file. The choice between the two is a trade-off.

Use an array when the dataset is small, the script processes it in one run, and order or keyed lookup matters. Counting shells, as in section 6, is a good example: a few dozen keys, one pass, immediate report.

Use a temporary file when the dataset is large, when another program must read the results, or when the data forms a baseline for a later run. The integrity script in [[Bash-IO]] writes hashes to a file because they must be compared days later. A pipeline of `sort` and `uniq` is also preferable to a huge associative array, because it streams data instead of holding it all in memory.

A hybrid pattern is common: collect results in an array within one pass, sort the keys, then write the sorted output to a file. This gives fast counting and stable output order. Use `"${!array[@]}"` to obtain the keys, sort them, and read the sorted list into a second indexed array before printing. This avoids relying on the unordered nature of associative arrays described in section 3.

## References

- [GNU Bash Manual, "Arrays"](https://www.gnu.org/software/bash/manual/bash.html#Arrays) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "Shell Parameter Expansion"](https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameter-Expansion) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`bash(1)` man page](https://man7.org/linux/man-pages/man1/bash.1.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [`passwd(5)` man page](https://man7.org/linux/man-pages/man5/passwd.5.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2207: Prefer while read over word splitting"](https://www.shellcheck.net/wiki/SC2207) - ShellCheck contributors, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Arrays"](https://tldp.org/LDP/abs/html/arrays.html) - Mendel Cooper, current. Accessed 2026-11-25.
- [POSIX Shell Command Language](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html) - IEEE and The Open Group, IEEE Std 1003.1-2017, 2017. Accessed 2026-11-25.
- [Ubuntu 24.04 Documentation, "Command Line"](https://help.ubuntu.com/stable/ubuntu-help/terminal.html) - Canonical, 2024. Accessed 2026-11-25.
