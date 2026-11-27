# SKILL: Token Economy & Structural Codebase Navigation

> **Methodology:** SCAD (*Spec-Compiled Agentic Development*)
>
> **Enforcement Level:** MANDATORY (Resource & Context Window Governance)
>
> **Applies To:** All Coding, Code Review, and QA AI Agents

## 1. Purpose

In agentic software development, the single largest source of token waste, high latency, and context window degradation ("lost in the middle" hallucinations) is **blind codebase exploration**—reading entire files sequentially, running verbose test/build commands without output filtering, and re-discovering project architecture on every prompt.

Under SCAD, every task card is engineered as a **Zero-Exploration Task** backed by `AI_CONTEXT.min.md`. This Skill enforces strict token discipline so agents operate with surgical precision.

## 2. Core Directives (Inviolable Rules)

1. **Trust the Card & Compiled Context First:** Do NOT explore the repository to "understand the architecture." Read `AI_CONTEXT.min.md` and the active task card's **Embedded Context**; treat them as authoritative.
2. **Ban on Blind Full-Repository Scans:** Never run recursive full-file reads (`cat **/*`, broad directory dumps, or reading unrelated modules) when targeted symbol lookup is available.
3. **AST & Dependency Graph Priority:** Navigate code structurally via Abstract Syntax Trees (AST), symbol definitions, and call graphs rather than raw text dumps.
4. **Mandatory Output Compression (RTK / Log Filtering):** All terminal outputs (test runners, linters, compilers, `git diff`) MUST be filtered or compressed to strip passing noise and boilerplate.

## 3. Structural Navigation Protocol (AST & Graphs)

When you must inspect existing code outside the exact lines specified in your task card:

1. **Locate Symbols, Not Files:** Use AST-aware search tools, Language Server Protocol (LSP) symbol lookups, or dependency graph queries (`find_symbol`, `get_references`, `rg` with strict path/type filters) to pinpoint the exact interface, struct, or function signature.
2. **Read Targeted Line Ranges Only:** Once a symbol's location is identified, read **only** the relevant line range (e.g., interface definition or function signature + 20 lines of context) rather than loading a 1,000-line file into context.
3. **Trace Contracts via Interfaces:** Because SCAD enforces decoupled interfaces/adapters (Phase II), inspect the **interface contract file** rather than reading the internal implementation of external adapters.

## 4. Terminal & Log Compression Protocol (RTK)

Verbose CLI outputs rapidly exhaust context windows. Follow these rules for every shell execution:

1. **Use RTK (*Retrieval / Token Compression*) Wrappers:** Whenever RTK or equivalent CLI output compressors are installed in the environment, route shell commands through them (`rtk git diff`, `rtk test`, `rtk lint`) to automatically deduplicate stack traces, collapse passing test suites, and strip ANSI formatting.
2. **Silent Success, Verbose Failure:** Configure test and build commands with quiet/minimal flags by default (e.g., `pytest -q`, `go test ./...`, `npm test -- --silent`) so only failures and summary counts enter the context window.
3. **Truncate Repetitive Stack Traces:** When analyzing runtime errors, extract the root exception message and the top 5 application-level stack frames; never dump multi-megabyte log files into context.

## 5. Context Hygiene Between Sub-Tasks

* **Keep Working Memory Lean:** Do not re-read `MASTER_SPEC.md` (human prose) during coding tasks; rely exclusively on the compiled `AI_CONTEXT.min.md`.
* **Minimal Diff Verification:** Before finishing a card, inspect `git diff --stat` first to verify touched files, and inspect full diffs only for the files you modified.

## 6. Agent Self-Check Before Completing a Task

* [ ] Relying on `AI_CONTEXT.min.md` and card context without reading `MASTER_SPEC.md` prose.
* [ ] Zero full-file reads performed when a targeted symbol/AST lookup or line-range read sufficed.
* [ ] All test, build, and git commands executed with RTK compression or quiet/minimal output flags.
