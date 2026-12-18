# Safe C skills for coding agents

Teach your coding agent to write C and C++ that the [Safe C compiler](https://github.com/safe-c-project/safe-c)
checks for memory safety. The agent compiles with `safecc` (C) or `safec++` (C++), reads the errors, and applies
the safe rewrite each error suggests, until the file compiles. Code that compiles has no use after free,
dangling reference or out of bounds access outside `__unsafe` blocks.

## Install

**Claude Code**, as two prompts:

```
/plugin marketplace add safe-c-project/safe-c-skill
```
```
/plugin install safe-c@safe-c-project
```

**Codex:**

```bash
codex plugin marketplace add safe-c-project/safe-c-skill
codex plugin add safe-c@safe-c-project
```

**Any other agent** (Cursor, Copilot, Gemini, OpenCode, ...): copy [`AGENTS.md`](AGENTS.md) into your project,
or point your agent at [`skills/safe-c/SKILL.md`](skills/safe-c/SKILL.md) and
[`skills/safe-cxx/SKILL.md`](skills/safe-cxx/SKILL.md).

You also need the compiler: `brew install safe-c-project/tap/safe-c`, or a package from
[releases](https://github.com/safe-c-project/safe-c/releases/latest). The skills check for it and say how to
install it if it is missing.

## What's in it

| Skill | For | What the agent does |
|---|---|---|
| `safe-c` | C | adds annotations (`_Owned`, `__counted_by`, `_Nullable`), swaps refused libc calls, until `safecc -fsyntax-only` passes |
| `safe-cxx` | C++ | rewrites into the checked subset (`std::span`, an index, `std::vector` instead of `new[]`), until `safec++ -fsyntax-only` passes |

Before changing any code, the agent asks what you want:

- **Assess** (the default): error counts per file and per rule, the common fixes, and an effort estimate. No code changes.
- **Pilot**: port one file or module you name, with its tests passing.
- **Port all**: the whole project, one file at a time, tests after each.
- **New code only**: new and changed files build with the check on; the rest stays as it is.

Both skills tell the agent not to silence errors with `__unsafe` or by changing flags, and to stop and report when no
safe rewrite exists.

## Try it

Ask your agent: "How much work is it to port this project to Safe C?", "Make `src/parser.cpp` compile with safec++."
or "Port `buffer.c` to Safe C."

## License

Apache 2.0 with LLVM exceptions, like the compiler.
