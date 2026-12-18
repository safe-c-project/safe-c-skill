---
name: safe-c
description: Write or port C so the Safe C compiler (safecc, clang -fsafe-c) accepts it, which means it has no use after free, double free, leak, null dereference or out of bounds access outside __unsafe blocks. Use when a project builds with -fsafe-c or safecc, when asked to make C memory safe, or when fixing Safe C errors.
---

# Safe C

Safe C is C with a few annotations that say who owns memory and how big a buffer is. Code outside
`__unsafe` that compiles with `-fsafe-c` has no use after free, double free, leak, null dereference or
out of bounds access. Every annotation comes from one header, `safec.h`, and turns into nothing (or plain
GNU C) under GCC or a stock Clang, so the file still builds anywhere.

## Before you start: ask the user

Before touching code, ask one question with these options:

| Option | What you do | Changes code? |
|---|---|---|
| **Assess** (default) | run `-fsyntax-only` on every file; report errors per file and per rule, the most common fixes, and an effort estimate | no |
| **Pilot** | port one file or module the user names, end to end, tests passing | that part only |
| **Port all** | the whole project, one file at a time, tests after each file | yes |
| **New code only** | make new or changed files build with `-fsafe-c`, leave the rest | build files only |

For Pilot or Port all, also ask for the test command, if public headers may change, and if speed matters (if it
does, benchmark against the original before calling it done).
If speed matters, also ask whether run-time bounds checks are acceptable. Keep them (the default) unless a benchmark
shows they cost too much; then put only the hot functions under `__bounds_proven` (bounds proven at compile time, no
run-time checks) and add the checks it asks for. Do this last, as a small change, not while porting.
If the user gives no answer, do **Assess** and stop with the report.

## Setup

1. Check for the compiler: `safecc --version`. If it is missing:
   - macOS and Linux: `brew install safe-c-project/tap/safe-c`
   - or download a package from https://github.com/safe-c-project/safe-c/releases/latest
2. Other compilers need `safec.h` copied into the project. `safecc` includes it automatically.

## The loop

1. Check one file: `safecc -fsyntax-only file.c`. It only checks: no output files, and the build stays as it is.
2. Read the **first** error. Each one names the problem and what to do. Later errors are often caused by
   the first.
3. Fix it with an annotation or a rewrite from the tables below. Annotate the header first: every caller
   is then checked against it.
4. Repeat until the file compiles. Then build with `safecc` and run the tests: out of bounds indexes trap
   at run time.

## Annotations

A plain pointer means non-null and exactly one element.

| Annotation | Means | Example |
|---|---|---|
| `_Nullable` | may be null; check before use | `char *_Nullable getenv(const char *name);` |
| `__counted_by(n)` | points to `n` elements | `int sum(const int *__counted_by(n) v, size_t n);` |
| `__sized_by(n)` | points to `n` bytes | `void fill(void *__sized_by(n) dst, size_t n);` |
| `__null_terminated` | a string ending in 0 | `size_t len(const char *__null_terminated s);` |
| `_Owned` on a parameter | the function takes ownership | `void node_free(struct node *_Owned n);` |
| `T *_Owned` on a field or result | this pointer frees its target; moved, never copied | `struct node *_Owned _Nullable next;` |
| `_Take(place)` | moves an owner out of a field, leaving null | `return _Take(n->next);` |
| `_Noescape` | the function doesn't keep the pointer | `size_t count(const char *s _Noescape);` |
| `__unsafe { }` | not checked; keep it small | a system call, a hand-written allocator |

All annotations: https://github.com/safe-c-project/safe-c/blob/main/safe-c-docs/annotations.md

## Refused library functions

| Instead of | Use |
|---|---|
| `strcpy`, `strcat`, `sprintf`, `gets` | `snprintf(buf, sizeof buf, ...)`, `fgets` |
| `strncpy` | `snprintf` or `strlcpy` |
| `strtok`, `strsep` | `strcspn` for where each part ends |
| `localtime`, `ctime`, `asctime` | `localtime_r` and `strftime` |
| `tmpnam`, `mktemp` | `mkstemp` |

All of them: https://github.com/safe-c-project/safe-c/blob/main/safe-c-docs/library.md

## Libraries and headers

- **The C library** (`malloc`, `fopen`, string functions) is already known to the compiler.
- **Common libraries** come with a types file: zlib, zstd, lz4, bzip2, sqlite3, curl, openssl, libpng, libjpeg,
  libwebp, expat, pcre2, yaml, libuv, libevent, SDL, ncurses, freetype, FFmpeg. Nothing to set up.
- **Any other library**: a call into it is an error that names the types file to add. Write
  `~/.safe-c/types/<header>` (or a project directory passed with `-I`). It includes the real header, then
  declares each called function again with the annotations it lacks:

  ```c
  // ~/.safe-c/types/zlib.h
  #include_next <zlib.h>
  #pragma clang safe_c types

  int compress(Bytef *__counted_by(*destLen) dest, uLongf *destLen,
               const Bytef *__counted_by(sourceLen) source, uLong sourceLen);
  ```

  Write each declaration from the library's documentation: who frees the result (`T *_Owned`), how big a
  buffer must be (`__counted_by`), what may be null (`_Nullable`).
- **The project's own header that isn't ready**: `#pragma clang safe_c legacy` at its top. Its declarations are
  trusted and not checked.
- Types files and legacy headers are trusted, not checked: a wrong declaration lets a bug through. List every one
  you add in your report.

More: https://github.com/safe-c-project/safe-c/blob/main/safe-c-docs/types.md

## Rules for the agent

- Never silence an error with `__unsafe` to make a file compile. Use it only for code that can't be
  expressed safely, keep the block small, and say why in a comment.
- Never change compiler flags to make an error go away.
- If no annotation or rewrite fixes an error, stop and report the error and the code. Don't guess.
- Don't annotate or rewrite code the errors don't point at.
