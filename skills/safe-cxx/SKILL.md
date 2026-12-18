---
name: safe-cxx
description: Write or port C++ so the Safe C++ compiler (safec++, clang++ -fsafe-cxx) accepts it, which means it has no use after free, dangling references, iterator invalidation, out of bounds access or data races outside __unsafe blocks. Use when a project builds with -fsafe-cxx or safec++, when asked to make C++ memory safe, or when fixing Safe C++ errors.
---

# Safe C++

Safe C++ is a subset of standard C++ that the compiler can check. Code outside `__unsafe` that compiles
with `-fsafe-cxx` has no use after free, no dangling reference or view, no iterator used after its
container changed, no use after move, no data race, and every index is bounds checked. The file stays
ordinary C++ that any compiler builds.

## First: ask what the user wants

Before touching code, ask one question with these options:

| Option | What you do | Changes code? |
|---|---|---|
| **Assess** (default) | run `-fsyntax-only` on every file; report errors per file and per rule, the most common fixes, and an effort estimate | no |
| **Pilot** | port one file or module the user names, end to end, tests passing | that part only |
| **Port all** | the whole project, one file at a time, tests after each file | yes |
| **New code only** | make new or changed files build with `-fsafe-cxx`, leave the rest | build files only |

For Pilot or Port all, also ask: the command that runs the tests; whether public headers may change; and whether speed
matters (if yes, benchmark against the original before calling it done, see "Keep it fast").
If the user gives no answer, do **Assess** and stop with the report.

## Setup

1. Check for the compiler: `safec++ --version`. If it is missing:
   - macOS and Linux: `brew install safe-c-project/tap/safe-c`
   - or download a package from https://github.com/safe-c-project/safe-c/releases/latest
2. Safe C++ needs libc++ (its bounds checks come from hardened libc++).

## The loop

1. Check one file: `safec++ -std=c++20 -fsyntax-only file.cpp`. It only checks: no output files, and the
   build stays as it is.
2. Read the **first** error. Each one names the problem and the safe replacement. Later errors are often
   caused by the first.
3. Apply the rewrite from the error, or from the table below. Keep the change as small as the error.
4. Repeat until the file compiles. Then build and run the project's tests.

## Common rewrites

| Error is about | Rewrite |
|---|---|
| indexing or walking a raw pointer | an index into the container (`s[i]`), or `std::span` |
| a pointer and a length as parameters | `std::span<T>` or `std::span<const T>` |
| `const char *` and a length | `std::string_view` |
| a C array or `new T[n]` | `std::array<T, N>` or `std::vector<T>` |
| `new` / `delete` | `std::make_unique`, or a container |
| a reference or iterator used after the container changed | take it after the change, or keep an index instead |
| a struct field holding a reference, pointer or view | keep the borrow: `[[clang::lifetime_params(src)]]` on the struct, `[[clang::lifetime(src)]]` on the field, and a constructor taking what it borrows; or store an owning type (`std::string`, `std::vector`) or an index |
| objects pointing at each other (`Node *parent`) | an index into a vector (`uint32_t parent`) |
| an argument that overlaps a mutable reference argument | pass the object once, or copy what the call needs first |
| use after `std::move` | assign the variable a new value before using it again |
| `std::cout` / `std::cerr` | `std::println`, `std::printf` or `std::puts` |
| changing an object shared through `std::shared_ptr` | `std::shared_ptr<const T>`, or one owner (`std::unique_ptr`) |
| capturing a non-const object by reference | capture it as const, or pass it as a parameter |
| a struct that holds two views into different objects | the same, with one name per source: `[[clang::lifetime_params(a, b)]]`, `[[clang::lifetime(a)]]` on each field |
| a function passed to a library algorithm (a comparator, a predicate) takes writable references or views | make its parameters read-only: `const T &`, `std::span<const T>`; the algorithm may pass it the same element twice |

Prefer `[[clang::lifetime_params]]` over `[[gsl::Pointer]]` for your own classes: it tracks each field and lets code read the fields.

The full list of rules: https://github.com/safe-c-project/safe-c/blob/main/safe-c-docs/safe-cxx-rules.md

## Libraries and headers

- **The standard library** is trusted, and must be libc++ (`-stdlib=libc++` on Linux). Its classes are already
  known: `std::vector` owns, `std::span` and `std::string_view` are views.
- **A third-party library's view or container classes** (like PyTorch's `c10::ArrayRef`) are unknown to the
  compiler, so code using them is refused. Don't change the library. Add an `APINotes.apinotes` file next to
  its header, include the library with `-isystem`, and add `-fapinotes`:

  ```yaml
  Name: c10
  Namespaces:
    - Name: c10
      Tags:
        - Name: ArrayRef
          SafeCXXKind: view     # owner for a container
  ```

  Mark a class `view` or `owner` only if it really behaves like `std::span` or `std::vector`.
- **The project's own containers**, or no standard library at all (`-nostdinc++`): put the container in a header
  included with `-isystem` and mark it `[[gsl::Owner]]`. Its own code is trusted like `std::vector`'s; code
  that uses it is checked. Indexing must check bounds.
- **A header that isn't ported yet**: mark its functions `__unsafe`, or call it only from files built without
  `-fsafe-cxx`. Files built with and without `-fsafe-cxx` link together.
- APINotes, `-isystem` headers and `__unsafe` functions are all trusted, not checked. List every one you add
  in your report.

More: https://github.com/safe-c-project/safe-c/blob/main/safe-c-docs/adoption-cxx.md

## Keep it fast

A port that compiles can still be slower than the original, from rewrites that copy or rescan data. Benchmark
the port against the original before calling it done, and check the output is byte-identical. The usual
slowdowns, and the safe way to avoid each:

| Slowdown | Safe fix |
|---|---|
| copying text into an owned `std::string` so a struct can keep it | keep the source text alive in one owner and store `(offset, length)` spans into it |
| a `memcpy` word load replaced by `memchr` or a byte loop | build the word from indexed bytes: `w \|= uint64_t(uint8_t(s[i + k])) << (8 * k)` for `k` in 0..7; clang turns it into one 8-byte load and one bounds check |
| a `find` from the cursor inside a loop over the same string | scan once, or keep where the last search stopped, so it isn't quadratic |
| a `std::pmr` arena dropped for one allocation per node | reuse containers (`clear()` keeps capacity) and `reserve` up front |

Example: a Markdown parser's port was 1.5x slower than the original. The first three fixes brought it to 1.03x,
with no `__unsafe`.

## Rules for the agent

- Never silence an error with `__unsafe` to make a file compile. Use it only for code that can't be
  expressed safely (a system call, a hand-written container), keep the block small, and say why in a comment.
- Never change compiler flags to make an error go away.
- If no safe rewrite exists for an error, stop and report the error and the code. Don't guess.
- Don't rewrite code the errors don't point at.
- A function's result borrows from its parameters, so returning a view of a parameter is fine. Returning a
  view of a local is not.
- After the file compiles, build it with `safec++` and run the tests: out of bounds indexes trap at run time.
