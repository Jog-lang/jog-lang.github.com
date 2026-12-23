---
title: Toolchain
---

# Toolchain

JogCompiler’s product binary is Zig-hosted **`jog`** on branch **`develop`** (`v2` is a deprecated alias of `develop`). It typechecks, lowers to IR, and either emits native asm (linked with `zig cc`) or C for Emscripten.

Archives: `seed` (C `jog`), `develop-jogc` (self-hosted `jogc`). Same command *names* where they overlap, but day-to-day docs target the Zig tip only.

## Commands

```
usage: jog <command> [args]
```

| Command | Does |
|---|---|
| `version` / `help` | Version string / usage |
| `roots` | Print std/core discovery |
| `parse` / `symbols` | Debug / LSP symbols |
| `ide …` | JSON IDE queries (JogLSP) |
| `check` | Load and typecheck — **stops before lowering** |
| `test` | Build+run `@test` / `@fuzz` corpus in root-module `*.test.jog` (see flags) |
| `build` | Native or `--target wasm32-emscripten` executable |
| `emit-object` | Library `@export` fns → native object/archive + `.symbols` |
| `bindgen` | Generate Jog `extern` bindings from a C header (libclang) |
| `deps` | Source paths or `--module` flags |

Common flags:

- Path: `.jog` file, directory with `jog.mod`, or `jog.mod`
- `--module name=dir` — map a `require`d module (repeatable)
- `build`: `-o OUT`, `--keep-asm`, `--keep-c`, `--race`, `--object PATH`, `--target wasm32-emscripten`, `--libdir` / `-L`
- `test`: `--all`, `--fuzz NAME`, `--fuzz-iters N`, `--fuzz-seed N` (coverage-guided mutation)
- `check`: `--diag=json`, `--test`
- `deps --flags` — print `--module` flags for a tool or editor
- `emit-object`: `-o OUT.a|OUT.o` for a library path; writes a sibling `OUT.symbols`

## Environment

| Variable | Meaning |
|---|---|
| `JOG_ROOT` | Folder containing `std/` and `core/` |
| `JOG` | Compiler path for JogBuild / JogLSP |
| `JOG_BUILD` | Path to `jog-build` (JogLSP module flags) |
| `JOG_CACHE` | JogBuild module cache |
| `JOG_INDEX` | JogBuild package index root |
| `EMCC` | Emscripten override |

## Diagnostics

Text on stderr: `file:line:column: severity: message`.

`jog check --diag=json` prints JSON Lines on stdout with `file`, `line`, `column` (1-based bytes), `severity`, `message`.

## Wasm note

On `--target wasm32-emscripten`, non-yielding `go` work can run today, but stackful coroutine suspension still waits on host support for Wasm stack-switching and/or JSPI. Until then, `yield` and channel park points panic on wasm instead of behaving like native.

## Building from source

See [Getting started](../getting-started/). Branches: [Links](../links/).
