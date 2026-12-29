<p align="center"><img src=".github/header.svg" alt="blood-highlight: Line-based syntax highlighting" width="100%"></p>

# blood-highlight

[![CI](https://github.com/msalexms/blood-highlight/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-highlight/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-highlight?color=d3202f)](https://github.com/msalexms/blood-highlight/releases) ![Blood 0.0.23](https://img.shields.io/badge/Blood-0.0.23-d3202f) ![Platforms](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-highlight.svg)](https://bloodpkg.org/pkg/msalexms/blood-highlight/)

**Line-based syntax highlighting for Blood.**

Tell a file's language from its name, then turn one line at a time into coloured spans, carrying multi-line comments and strings from each line to the next. It suits editors and viewers that only draw the lines on screen. The colours are yours; it has no dependencies and does no I/O.

## Features

- One line at a time: a span list and the state for the next line.
- Spans are in order, do not overlap, lie on UTF-8 boundaries and together cover the line, for any input.
- `advance` computes only the state, to skip lines that are not drawn.
- Language detection from the name or path, else from a `#!` line or the first 4096 bytes.
- Programming, configuration and markup languages, plus logs and a generic fallback.
- Thirteen kinds of span, including errors, warnings and successes in logs.

## Install

Requires Blood 0.0.23. With Blood 0.0.19, use [`v0.1.1`](https://github.com/msalexms/blood-highlight/tree/v0.1.1). Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep { name: "highlight", source: .Git { url: "https://github.com/msalexms/blood-highlight", tag: "v0.1.2" } }
]
```

Then run `blood pkg lock`.

## Quick start

```blood
let lang = highlight.detect("main.rs", source)
let state = highlight.State.start()
for text in source.split("\n") {
    let (spans, next) = highlight.line(lang, text, state)
    for span in spans {
        // text[span.start..span.end] is a span.kind
    }
    state = next
}
```

## Guide

### Languages

Rust, Blood, Python, JavaScript / TypeScript, JSON, TOML, YAML, shell, INI and config files, Nginx, Markdown, HTML / XML, CSS, Go, C / C++, Java / C# / Kotlin, PHP, SQL, Lua, Dockerfile, Makefile, logs, plain text, and a generic fallback.

## API

| API | What it does |
| --- | --- |
| `detect(file_name, content)` | The `Lang` of a file; `Generic` when nothing says which |
| `line(lang, text, state)` | The spans of one line (without its line break) and the state for the next |
| `advance(lang, text, state)` | Only the state, without building spans |
| `State`, `State.start()` | Comparable and copyable; `start()` before the first line |
| `Span` | `start`, `end` in bytes, and `kind` |
| `Kind` | `Text`, `Comment`, `String`, `Number`, `Keyword`, `Func`, `Type`, `Key`, `Punct`, `Heading`, `Error`, `Warn`, `Ok` |
| `Lang.id`, `Lang.is_stateful` | A short name; whether a line can depend on the lines above |

## Platforms

Linux and Windows. It is plain Blood with no calls to the system; CI runs the tests on Linux.

## Limits

- A scanner, not a parser: it does not know scopes, so colouring is approximate.
- `Java` also covers C#, Kotlin, Swift, Scala and Dart, with the C keyword list.
- Interpolations are coloured as part of their string; a shell-style variable in braces ends with its line.
- Markdown fences are not highlighted in their own language.
- Shell, SQL and YAML strings and here-documents are not followed onto the next line (a trailing backslash is).
- `<script>` and `<style>` contents are coloured as markup text.
- In CSS, `//` colours the rest of the line as a comment, as in SCSS and Less, unless a `:` goes before it, as in a URL.

## Development

```sh
blood test
```

## Related

- [blood-editor](https://github.com/msalexms/blood-editor): the headless core of a code editor.
- [blood-filesearch](https://github.com/msalexms/blood-filesearch): search in files too big to load.
- [blood-settings](https://github.com/msalexms/blood-settings): settings and terminal themes as data.

## Licence

MIT, see [LICENSE](LICENSE).
