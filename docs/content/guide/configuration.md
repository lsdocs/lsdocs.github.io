---
nav_order: 2
---

# Configuration

A project is configured by `lsdocs.toml`. Paths in it are relative to the
directory it is in, the **project directory**. Unknown keys are errors, so
typos are caught.

```toml
[project]
name = "My Project"
version = "2.1"

[site]
title = "My Docs"
base_url = "https://example.com/docs/"

[build]
source_dir = "docs"
output_dir = "site"

[[plugins]]
name = "markdown"
builtin = "parser-myst"

[[plugins]]
name = "html"
builtin = "render-html"
```

with the plugins' settings in files of their own beside it (see
[Plugin settings](#plugin-settings)):

```toml
# .config/lsdocs/html/settings.toml
heading_anchors = false
```

## `[project]`

What the project documents. Plugins are told both; ext-ref writes them
into the project's inventory (see [ext-ref](../plugins/index.md#ext-ref)).

| Key | Meaning |
|---|---|
| `name` | The project's name. |
| `version` | The version it documents, `"2.1"`. The environment variable `LSDOCS_VERSION` overrides it (a release tag in CI, say), and `lsdocs build version VERSION` overrides both. |

`lsdocs build version VERSION` builds one version of a versioned site
into its own folder of the output directory, with the `versions` plugin:
see [Versioned docs](versions.md).

## `[site]`

| Key | Meaning |
|---|---|
| `title` | The site's title, shown by the HTML theme. |
| `base_url` | Where the site is served from. An absolute URL (`https://...`) also lets `render-html` write a sitemap and canonical links. In a versioned build the version's folder is added to it (`https://example.com/docs/2.1/`). |

## `[build]`

| Key | Default | Meaning |
|---|---|---|
| `source_dir` | `"docs"` | The directory holding the pages and other files. |
| `output_dir` | `"site"` | The directory the site is written to, and the files of [other formats](formats.md). |

The environment variables `LSDOCS_SOURCE_DIR`, `LSDOCS_OUTPUT_DIR` and
`LSDOCS_BASE_URL` override these settings, and the command-line flags
`--source-dir`, `--output-dir` and `--base-url` override both. On
ReadTheDocs, `READTHEDOCS_CANONICAL_URL` (the version's URL there)
stands in for `LSDOCS_BASE_URL` when that is not set: it overrides
`[site] base_url`, and `--base-url` overrides it.

The HTML theme is not chosen here but in render-html's settings
(`theme = "plain"` in `.config/lsdocs/html/settings.toml`; see
[render-html](../plugins/index.md#render-html)); a `theme` key under
`[site]` is an error.

## `[[plugins]]`

Each entry adds a plugin. **Order matters**: the first parser that takes
a file's extension parses it, the first renderer of a
[format](formats.md) renders it, and hooks of the same stage and priority run in the order their plugins
are listed. Each hook's stage and priority come first, so the order of
the list only breaks ties (`lsdocs build --graph` prints the order).

| Key | Meaning |
|---|---|
| `name` | A unique name, used in messages. |
| `builtin` | A plugin that ships with lsdocs, run inside it (see [Built-in plugins](../plugins/index.md)). |
| `command` | A program to run, with its arguments: `["./my-plugin", "--fast"]`, `["uv", "run", "my-plugin"]`, `["node", "plugin.js"]`. |
| `transport` | `"stdio"` (the default) or `"pipe"`, for plugins run as programs. |
| `files` | Glob patterns limiting which source files the plugin handles, relative to the source directory: `["api/**"]`. |
| `overrides` | Definitions of earlier plugins this one replaces: `[{ directive = "note" }, { role = "ref" }, { node = "custom:x" }]`. |

Each entry has exactly one of `builtin` and `command`. Plugins run as
programs start in the project directory.

### Executables in place of built-ins

Each built-in plugin also ships on its own, as an executable named
`lsdocs-<builtin>` (see [Built-in plugins](../plugins/index.md#executables)
for where to get each). Its `run-plugin` serves the plugin, so a project
can use another version than the one built into lsdocs, such as a fix
not yet in an lsdocs release, or a newer plugin with an older lsdocs:

```toml
[[plugins]]
name = "rst"
command = ["lsdocs-parser-rst", "run-plugin"]
```

It need not be installed: `command = ["uvx", "lsdocs-parser-rst",
"run-plugin"]` runs it from PyPI. lsdocs and a plugin work together
when their protocol versions match (`lsdocs-parser-rst --version` prints
the plugin's): the same `0.MINOR`, or from 1.0 on the same major version.

### Definitions and overrides

A directive, role or node kind is defined once. A plugin that defines
one a parser builds in (reStructuredText's `note`, say), one of
lsdocs's own node kinds, or one an earlier plugin defines, stops the
build with an error naming both, unless it is an **override**: the
plugin marks the definition so itself, or its entry lists it under
`overrides`. An override replaces the earlier definition, and lsdocs
logs it (`extras overrides `note` (rst built-in)`). Listing it under
`overrides` settles a clash between two plugins you cannot change.

### Collections nobody reads

A plugin that writes a collection no configured plugin reads gets a
warning at startup (`<plugin> writes `<name>`, which no configured plugin
reads; its entries are dropped`), and is told so, so it can skip the
work. Add the plugin that reads it, or ignore the warning.
`lsdocs shapes` lists every collection with its writers and readers.

## Plugin commands

A plugin may offer commands: command-line tools of its own, such as
parser-rst's `rst-linter`. In a project, `lsdocs <name> [args...]` runs
one:

```sh
lsdocs rst-linter docs/ --fix
```

lsdocs finds the plugin of the project that offers `<name>` and runs its
command with the arguments after the name as they are (`--help` included),
reading and writing the terminal. The command gets the current directory
as `cwd`; the plugin itself runs in the project directory. lsdocs exits
with the command's exit code. Ctrl+C is the command's to handle when its
plugin runs as a program: lsdocs waits for it to exit (with 130 if
Ctrl+C ended it). `lsdocs commands` lists the commands the project's
plugins offer, with each one's plugin.

The project is the nearest `lsdocs.toml` in the current directory or a
directory above it. Outside a project there are no plugins to ask: run
the plugin's executable instead, `lsdocs-parser-rst rst-linter docs/
--fix`.

An unknown name, or one two plugins offer, exits with 2 and says why. A
command named like one of lsdocs's own subcommands (`build`, `lint`, ...)
can't be run through lsdocs, and `lsdocs commands` warns about it. Each
call starts the project's plugins to ask them, so it takes as long as
starting them.

## Plugin settings

A plugin's settings are not in `lsdocs.toml`: each plugin reads its own
files from the `.config/` directory next to it (or in the working
directory, without a config file), in whatever format it chooses. lsdocs'
own plugins read `.config/lsdocs/<name>/settings.toml`, `<name>` being
the plugin's `name` above, so two instances of one plugin keep separate
settings:

```toml
# .config/lsdocs/toc/settings.toml
depth = 2
```

parser-rst reads docutils' `docutils.conf` there instead (see
[Built-in plugins](../plugins/index.md#parser-rst)). Plugins read their
settings when they start; a change to a settings file is a change of
settings (cached results are not reused, and `lsdocs serve` restarts the
plugins). Paths in settings are relative to the project directory.
