---
nav_order: 1
---

# Getting started

## Install

lsdocs is not published yet. Install it from its repository with a
stable Rust toolchain:

```sh
cargo install --git https://github.com/lsdocs/lsdocs lsdocs
```

This installs the `lsdocs` command.

## Create a site

```sh
lsdocs init my-docs
```

creates `my-docs/lsdocs.toml`, with the built-in plugins, and
`my-docs/docs/index.md`. Pages go under `docs/`, in Markdown (`.md`) or
reStructuredText (`.rst`); anything else there, such as images, is copied
to the output as it is.

## Build

```sh
lsdocs build
```

writes the site to `site/`. Problems in the pages, such as a link to a
missing file, are reported with their location. For a problem in a doc
comment, that is the place in the source code. Errors make the command
fail. `--config` points at another configuration file, and
`--output-dir`, `--source-dir` and `--base-url` override the
configuration.

A reference to something nothing defines (`` :ref:`nowhere` ``, a
`py:func` no plugin or inventory knows) is a `missing-reference`
warning; warnings do not fail the build unless `-W`
(`--fail-on-warning`) is given, which fails it after building
everything.

reStructuredText documents are also checked with rst-linter, configured
by `rst-linter.toml` files (at the project root, and in any directory
below it to override settings there). Its findings never fail a build,
even with `-W`. In a terminal, a build prints one line counting them
(each one is logged with `-v`); in CI (the `CI` environment variable
set) or when the output is not a terminal, it prints each one as `info`.
A finding on the same text as a build warning is always printed after
it.

`lsdocs lint` lists the findings at their own severity, with the problems
the parsers report (syntax errors, unknown roles and directives), those in
the doc comments a page shows included, but not broken links or other
build problems. It runs the build up to rendering
and writes nothing to the output folder. Paths after it (`lsdocs lint
docs/guide`) limit what it lists. `--fix` applies the fixes that keep the
meaning and lists what is left; `--format json` prints JSON. It exits with
1 when something at `--level` (default `warning`) or above is listed, and
2 when the build fails, so a CI job can run it as a check.

rst-linter also runs on its own, as a [plugin command](configuration.md#plugin-commands):
`lsdocs rst-linter docs/ --fix` lints the files given without a build.

Results are cached in `.lsdocs-cache/` next to the configuration, so
rebuilding unchanged pages is quick. `--no-cache` skips the cache, and
what plugins keep in it (the API plugins, what they read from source code),
but not what they downloaded, such as [fonts](themes.md#fonts).

A build deletes the files the last build wrote to the output directory
and this one did not (a page whose source is gone, an old theme asset),
and the directories that are then empty.
It knows them from `.lsdocs-cache/outputs.json`, which is kept with
`--no-cache` too. Other files in the output directory are left alone.

## Serve

```sh
lsdocs serve
```

builds the site, serves it on <http://127.0.0.1:8000> (`--port` and
`--host` change that), and rebuilds and reloads the open page whenever a
source file, the configuration or a template changes.

## Troubleshooting

`-v` (or `-vv`) shows more of what lsdocs does, and `--trace-rpc` logs every
message exchanged with plugins, which helps when writing one.
