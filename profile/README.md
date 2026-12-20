<p align="center">
  <a href="https://morrow-lang.org/"><img src="https://raw.githubusercontent.com/morrow-lang/morrow/main/site/assets/morrow-1-social.png" alt="Morrow, an embeddable scripting language" width="720"></a>
</p>

<p align="center">
  <a href="https://morrow-lang.org/#game">Try the demos</a> ·
  <a href="https://morrow-lang.org/playground.html">Playground</a> ·
  <a href="https://morrow-lang.org/config.html">Config Studio</a> ·
  <a href="https://morrow-lang.org/docs.html">Docs</a> ·
  <a href="https://github.com/morrow-lang/morrow/releases/latest">Releases</a>
</p>

Morrow is a small, statically typed language for scripts and plugins. Your app decides which functions a script can call and how much work and memory it can use. You can record a run, change the script and replay it offline without repeating calls to the outside world.

## Try Morrow 1.5.1

Open the [configuration playground](https://morrow-lang.org/playground.html#config). Change `Some(8080)` to `Some(443)`. The web port and firewall rule change together. Try `Some(65536)` to see the compiler reject an invalid port.

Morrow 1.5.1 lowers Linux binaries and PyPI wheels to glibc 2.28 (`manylinux_2_28`), adds `snapshot()`, `restore()` and `replay()` to `@morrow-lang/morrow`, switches `morrow init` to npm and PyPI, and proves the static prover's core rules with Kani in CI (alongside 349,539,447 simulation VM runs with zero failures). See the [1.5.1 changelog](https://github.com/morrow-lang/morrow/blob/main/CHANGELOG.md#151---2026-12-20).

Install the CLI with `brew install niklas-heer/tap/morrow` or [download a binary for Linux, macOS or Windows](https://github.com/morrow-lang/morrow/releases/tag/v1.5.1).

```sh
morrow run -e '"Straße".to_uppercase()'
```

The result is `"STRASSE"`. To try [recursive records](https://morrow-lang.org/docs.html#recursive-records), open the [playground](https://morrow-lang.org/playground.html#tour) and select **Methods**. Replace the code with this example and click **Run main()**.

```morrow
record Section {
    name: String,
    children: List<Section> = [],
}

pub fn main() -> Int {
    let files = Section(name: "Files")
    let menu = Section(name: "Start", children: [files])
    menu.children.len()
}
```

The result is `1`. The start menu has one child. Its Files section uses the default empty list.

## Build with Morrow

- [Embed the runtime](https://github.com/morrow-lang/morrow#embedding) in Rust, C, C++, Zig, Go, Python, JavaScript/TypeScript, Swift, C#, or Java/Kotlin (plus experimental C ABI bindings). Rust hosts can [reuse a session](https://morrow-lang.org/docs.html#rust-session) across plugin calls and keep a transcript when a call fails.
- [Explore the standard library](https://morrow-lang.org/docs.html#stdlib) and its 27 modules. The [Zeile benchmarks](https://github.com/morrow-lang/morrow/blob/main/benchmarks/zeile.md) show how much fuel and memory editor plugins use on long lines.
- [Write typed configuration](https://morrow-lang.org/config.html) and export JSON, YAML, TOML, KDL or JSON Schema.
- [Set up your editor](https://github.com/morrow-lang/morrow/tree/main/editors) or [compare the benchmarks](https://github.com/morrow-lang/morrow/tree/main/benchmarks).

The [Morrow repository](https://github.com/morrow-lang/morrow) contains the language specification, compiler, virtual machine, bindings and website. [Morrow Native](https://github.com/morrow-lang/morrow-native) is an archived compiler prototype.
