<p align="center">
  <a href="https://morrow-lang.org/"><img src="https://raw.githubusercontent.com/morrow-lang/morrow/main/site/assets/morrow-1-social.png" alt="Morrow, an embeddable scripting language. See what your code will do tomorrow." width="720"></a>
</p>

Morrow is a small, typed language for code you want to check before it runs. Use it to add scripts and plugins to your app, or to share small command line tools.

| Project | What you can do with it |
| --- | --- |
| [**Morrow**](https://github.com/morrow-lang/morrow) | Embed the language in your app. You decide which functions a script can call and how much work and memory it may use. [Change the rules of a running game](https://morrow-lang.org/#game) to see how it works. |
| [**Besuch**](https://github.com/morrow-lang/besuch) | Run a Morrow script from GitHub and choose what it may do on your computer. [Switch permissions in the demo](https://besuch.nheer.io/#demo) and watch the danger change. |

## Why Morrow

- **You see what a script can do.** Access to files, programs or your app's functions is part of a script's type. The compiler finds a forbidden call before anything runs.
- **Runs repeat exactly.** Record a run, change the code and replay it offline. Morrow shows which calls and results changed, without sending anything twice.
- **Scripts stay within limits.** Every run has a budget for work and memory, so an endless loop ends by itself.

```morrow
pub pure fn complete(prefix: String) -> List<String> {
    ["map", "match", "max", "print"].filter(|word| word.starts_with(prefix))
}

pub pure fn main() -> List<String> {
    complete("ma")
}
```

`pure` means that this editor plugin can't touch anything outside. It returns `["map", "match", "max"]`.

## Start here

- [Try Morrow in your browser](https://morrow-lang.org/playground.html), with nothing to install.
- [Install the command line tool](https://morrow-lang.org/#install) and [read the docs](https://morrow-lang.org/docs.html).
- [Embed Morrow](https://github.com/morrow-lang/morrow#embedding) in Rust, C, Go, Python, JavaScript and other languages.
- [Write typed configuration](https://morrow-lang.org/config.html) and export it as JSON, YAML or TOML.
- [Write a script for Besuch](https://github.com/morrow-lang/besuch#write-your-own-script) that others can run safely.

See what's new in the changelogs of [Morrow](https://morrow-lang.org/changelog.html) and [Besuch](https://besuch.nheer.io/changelog). Found a problem? Open an issue in the project's repository.
