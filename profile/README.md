<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/morrow-lang/morrow/main/docs/assets/morrow-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/morrow-lang/morrow/main/docs/assets/morrow-logo.svg" alt="Morrow logo" width="112" height="112">
  </picture>
</p>

<h1 align="center">Morrow</h1>

<p align="center">
  <strong>Readable code. Native programs.</strong>
</p>

<p align="center">
  A statically typed, functional programming language with Python-like syntax
  that compiles to native executables.
</p>

<p align="center">
  <a href="https://morrow-lang.org"><strong>morrow-lang.org</strong></a> ·
  <a href="https://github.com/morrow-lang/morrow">Compiler</a> ·
  <a href="https://github.com/morrow-lang/morrow/blob/main/docs/LANGUAGE_GUIDE.md">Language guide</a> ·
  <a href="https://github.com/morrow-lang/morrow/tree/main/examples">Examples</a> ·
  <a href="https://github.com/morrow-lang/morrow/blob/main/ROADMAP.md">Roadmap</a>
</p>

```rust
fn greet(name: String) -> String:
    "Hello, {name}!"

fn main():
    println(greet("Morrow"))
```

## Why Morrow?

- **Code that reads clearly.** Significant indentation, inferred types, immutable
  bindings and expressions that return values keep everyday programs direct.
- **Errors you can see.** `Option`, `Result` and exhaustive pattern matching make
  absence and failure explicit, and the compiler checks that results are handled.
- **Native programs.** Cranelift generates machine code and a Rust runtime supplies
  memory management and services. Compiled programs run without the compiler.
- **Tools in the box.** Formatter, REPL, source tests, documentation generator and
  a language server ship with the compiler.
- **A full-stack path.** The same typed application can run as supervised native
  actors and as a reactive WebAssembly browser client over typed WebSockets.

## Projects

| Repository | What it is |
| --- | --- |
| [**morrow**](https://github.com/morrow-lang/morrow) | The language: Rust compiler, Cranelift backend, runtime, LSP and CLI |
| [**morrow-lang.github.io**](https://github.com/morrow-lang/morrow-lang.github.io) | Source for [morrow-lang.org](https://morrow-lang.org) |

## Try it

You need **rustup** and a host compiler/linker (Xcode command-line tools on macOS,
GCC/Clang with platform development libraries on Linux).

```sh
git clone https://github.com/morrow-lang/morrow.git
cd morrow
cargo xtask build --release
./bin/morrow run examples/tiny_cli.mr
```

## Status

**Early preview, with a working Rust implementation.** Native execution and release
installation are verified on macOS ARM64 and Linux ARM64. Syntax and APIs are still
evolving. See [what is verified](https://github.com/morrow-lang/morrow/blob/main/docs/RUST_WORKSPACE.md),
[what remains](https://github.com/morrow-lang/morrow/blob/main/docs/RELEASE_READINESS.md)
and the [language status across targets](https://github.com/morrow-lang/morrow/blob/main/docs/LANGUAGE_STATUS.md).

Questions, bug reports and design discussion are welcome in
[issues](https://github.com/morrow-lang/morrow/issues). Contributors should start
with the [design](https://github.com/morrow-lang/morrow/blob/main/DESIGN.md),
[roadmap](https://github.com/morrow-lang/morrow/blob/main/ROADMAP.md) and
[decision record](https://github.com/morrow-lang/morrow/blob/main/DECISIONS.md).

<sub>Released under the <a href="https://github.com/morrow-lang/morrow/blob/main/LICENSE">MIT License</a>.</sub>
