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

## Try Morrow 1.2.0

Install the CLI with `brew install niklas-heer/tap/morrow` or [download a binary for Linux, macOS or Windows](https://github.com/morrow-lang/morrow/releases/tag/v1.2.0).

```sh
morrow run -e '"Straße".to_uppercase()'
```

The result is `"STRASSE"`. To try [Unicode cursor movement](https://morrow-lang.org/docs.html#std-unicode), open the [playground](https://morrow-lang.org/playground.html#tour) and select **Methods**. Replace the code with this example and click **Run main()**.

```morrow
import std.unicode

pub pure fn main() -> Int {
    unicode.next_grapheme("👩🏽‍💻!", 0)
}
```

The emoji takes 15 UTF-8 bytes. The function returns `15`, the position of the exclamation mark. An editor can move the cursor past the entire emoji in one step.

## Build with Morrow

- [Embed the runtime](https://github.com/morrow-lang/morrow#embedding) with one of 17 host bindings. Pause a script while your app handles a request, then resume it with the result.
- [Explore the standard library](https://morrow-lang.org/docs.html#stdlib) and its 27 modules. The [Zeile benchmarks](https://github.com/morrow-lang/morrow/blob/main/benchmarks/zeile.md) show how much fuel and memory editor plugins use on long lines.
- [Write typed configuration](https://morrow-lang.org/config.html) and export JSON, YAML, TOML, KDL or JSON Schema.
- [Set up your editor](https://github.com/morrow-lang/morrow/tree/main/editors) or [compare the benchmarks](https://github.com/morrow-lang/morrow/tree/main/benchmarks).

The [Morrow repository](https://github.com/morrow-lang/morrow) contains the language specification, compiler, virtual machine, bindings and website. [Morrow Native](https://github.com/morrow-lang/morrow-native) is an archived compiler prototype.
