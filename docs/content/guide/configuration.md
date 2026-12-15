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
| `output_dir` | `"site"` | The directory the site is written to. |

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
a file's extension parses it, the first renderer renders the site, and
and hooks of the same stage and priority run in the order their plugins
are listed. Each hook's stage and priority come first, so the order of
the list only breaks ties (`lsdocs build --graph` prints the order).

| Key | Meaning |
|---|---|
| `name` | A unique name, used in messages. |
| `builtin` | A plugin that ships with lsdocs, run inside it (see [Built-in plugins](../plugins/index.md)). |
| `command` | A program to run, with its arguments: `["./my-plugin", "--fast"]`. |
| `runtime` | `"python"` with `module` (run as `python -m <module>`), or `"node"` with `entry` (run as `node <entry>`). |
| `transport` | `"stdio"` (the default) or `"pipe"`, for plugins run as programs. |
| `files` | Glob patterns limiting which source files the plugin handles, relative to the source directory: `["api/**"]`. |
| `overrides` | Definitions of earlier plugins this one replaces: `[{ directive = "note" }, { role = "ref" }, { node = "custom:x" }]`. |

Each entry has exactly one of `builtin`, `command` and `runtime`. Plugins
run as programs start in the project directory. `LSDOCS_PYTHON` and
`LSDOCS_NODE` name the interpreters for the `python` and `node` runtimes.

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
