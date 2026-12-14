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

Both tell the agent not to silence errors with `__unsafe` or by changing flags, and to stop and report when no
safe rewrite exists.

## Try it

Ask your agent: "Make `src/parser.cpp` compile with safec++." or "Port `buffer.c` to Safe C."

## License

Apache 2.0 with LLVM exceptions, like the compiler.
