<p align="center">
  <img src="https://raw.githubusercontent.com/morrow-lang/morrow/main/docs/assets/header.png" alt="Morrow: Prove, Pause, Replay" width="100%">
</p>

<h1 align="center">Morrow</h1>

<p align="center">
  <strong>A tiny, statically typed, deterministic, sandboxed embeddable scripting and configuration language.</strong>
</p>

<p align="center">
  <a href="https://morrow-lang.org"><strong>Website</strong></a> ·
  <a href="https://morrow-lang.org/playground"><strong>Live Playground (WASM)</strong></a> ·
  <a href="https://morrow-lang.org/config"><strong>Config Studio</strong></a> ·
  <a href="https://morrow-lang.org/docs"><strong>Docs</strong></a> ·
  <a href="https://github.com/morrow-lang/morrow/releases/latest"><strong>Releases</strong></a>
</p>

Morrow compiles a small, statically typed language to 32-bit bytecode and runs it on a zero-dependency `#![no_std]` virtual machine. Embed it across **10 host ecosystems** (**Rust, C99, C++20, Zig, Go, Python, Swift, C#, Java 22+ / Kotlin, and JavaScript / TypeScript over WASM**), evaluate typed configuration files into deterministic **JSON, YAML, TOML, KDL, and JSON Schema**, or run capability-gated standalone CLI scripts with `#!/usr/bin/env morrow`.

## Prove, Pause, Replay

1. **Prove before running.** Static typechecking, exhaustiveness checks, and bytecode-level capability auditing (`morrow reach` / `morrow run --plan`) tell hosts every `extern fn` an export can reach before executing a single instruction.
2. **Pause and cancel anywhere.** Execute in bounded instruction slices (`start` / `resume` / `cancel`) with deferred host calls that suspend cleanly without re-entrant C callbacks.
3. **Replay bit for bit.** Zero ambient I/O, no wall-clock time, finite floats, sorted maps. Record any production or CLI run (Rust API, C ABI v1 flight recorder, C#, or `morrow run --record`) and replay it offline to verify the exact value, trap, fuel, and peak memory.
4. **Standalone capability-gated scripts.** Write executable `.mr` scripts with `#!/usr/bin/env morrow`, evaluate one-liners with `morrow run -e`, inspect permissions with `--plan`, and opt into confined `sys` access via `--allow-*` flags while keeping the core VM 100% pure.
5. **Typed config to any format.** Write validated, testable configs in Morrow and materialize them directly to JSON, YAML, TOML, KDL, and JSON Schema (`morrow config eval|diff|schema`).

## Why Morrow over Lua and Rhai

Measured head-to-head on Linux `x86_64` with every engine verified against an independent Python oracle ([`benchmarks/`](https://github.com/morrow-lang/morrow/tree/main/benchmarks)):

| Workload | Morrow | Rhai 1.27.0 | Lua 5.5.1 | LuaJIT 2.1 |
| --- | ---: | ---: | ---: | ---: |
| Fresh sandbox (`cold_vm_new`) | **0.02 us** | 70.78 us (3,539x slower) | 7.17 us (358x slower) | 26.86 us (1,343x slower) |
| Cold plugin call | **27.51 us** | 180.20 us (6.6x slower) | 25.00 us | 38.49 us (1.4x slower) |
| Warm JSON + SHA-256 | **1.87 us** | 4.75 us (2.5x slower) | 50.11 us (26.8x slower) | 5.66 us (3.0x slower) |
| Warm 50-branch completer | **21.40 us** | 82.05 us (3.8x slower) | 8.71 us | 4.86 us |
| Stripped binary delta | **221 KiB** VM / **731 KiB** full | 1,585 KiB | 294 KiB | 606 KiB |

In production inside [zdeck](https://github.com/niklas-heer/zdeck), Morrow runs warm stepped shell completion plugins in **6.7 us p50** (`7.2 us p95`).

## Batteries included, zero third-party dependencies

- **16 pure standard library modules** (individually feature-gated in Rust): `std.data`, `std.json`, `std.yaml`, `std.toml`, `std.kdl`, `std.ini`, `std.duration`, `std.size`, `std.net`, `std.url`, `std.regex` (linear-time Thompson NFA), `std.semver`, `std.math`, `std.text`, `std.path`, `std.encoding`.
- **10 zero-dependency host bindings:** native Rust (`#![no_std]` + `alloc`), C99, C++20, Zig 0.16, Go 1.27, Python 3, Swift, C# (`.NET 8` / Godot / Unity), Java 22+ & Kotlin (FFM, zero JNI), and JavaScript / TypeScript (`@morrow-lang/morrow` over zero-import WASM).
- **Single-binary toolchain (`morrow`):** compiler, VM, formatter, `morrow test` with `mock`s, standalone `sys` scripting with `--plan` and `--allow-*`, `morrow run -e`, `morrow config eval|diff|schema`, `morrow reach`, `morrow replay`, `morrow bindgen --lang rust`, `morrow explain`, `morrow fix`, and zero-dependency `morrow lsp`.
- **Editor integrations:** Tree-sitter grammar, VS Code extension (`.vsix`), Zed extension, plus Neovim and Helix configs.
- **Zero-import WebAssembly:** Try the real compiler, all 16 stdlib modules, stepped VM, and config materializer live in your browser at [**morrow-lang.org/playground**](https://morrow-lang.org/playground) (`0` WASM host imports, ~396 KiB gzipped).

## Quickstart

```sh
# Run a script, inline expression, or embedded unit tests with mocks
morrow examples/hello.mr
morrow run -e '1 + 2 * 3'
morrow test --lib zdeck=examples/zdeck.mr examples/zdeck_completer.mr

# Inspect and run a capability-gated standalone script
morrow run --plan examples/sys_tool.mr
morrow run --allow-read=. examples/sys_tool.mr

# Materialize a typed Morrow config to YAML, TOML, KDL, JSON, or JSON Schema
morrow config eval deploy.mr --format yaml --stamp -o deploy.yaml
morrow config diff deploy_v1.mr deploy_v2.mr
morrow config schema deploy.mr

# Audit static host capabilities or generate typed Rust host bindings
morrow reach --lib zdeck=examples/zdeck.mr examples/zdeck_completer.mr
morrow bindgen --lang rust --mode stepped --interface examples/zdeck.mr --out src/bindings.rs
```

## Repositories

| Repository | Description |
| --- | --- |
| [**morrow-lang/morrow**](https://github.com/morrow-lang/morrow) | Core compiler, `#![no_std]` VM, 16-module stdlib, CLI, standalone `sys` scripting, LSP, WASM runtime, 10 host bindings (Rust/C/C++/Zig/Go/Python/Swift/C#/Java/JS), conformance suite, benchmarks, and website |
| [**morrow-lang/morrow-native**](https://github.com/morrow-lang/morrow-native) | Archived v1 standalone Cranelift/actor compiler prototype |
