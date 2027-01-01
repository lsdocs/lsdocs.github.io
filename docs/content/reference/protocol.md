---
title: Protocol
nav_order: 2
---

# The protocol

lsdocs talks to plugins with [msgpack-rpc](https://github.com/msgpack-rpc/msgpack-rpc/blob/master/spec.md)
messages, each framed by a 4-byte length, over the plugin's standard
input and output or a named pipe. The full specification is the
[wire protocol](wire.md) page (`spec/wire.md` in the
[lsdocs-protocol repository](https://github.com/lsdocs/lsdocs-protocol)),
with JSON Schemas for every message in `schema/` (also served here, under
`schema/`, and attached to its releases) and encoded examples in
`fixtures/`.

## Version

The protocol is at **`0.11.0`**, a semver version. lsdocs and a plugin
work together when their versions are compatible as Cargo's caret
requirements are: before 1.0, the same `0.MINOR` (`0.11.0` and `0.11.3`,
not `0.12.0`), since a minor version may break; from 1.0 on, the same
major version, whose changes only add fields and features older peers
can ignore.

## Methods

| Method | From | Purpose |
|---|---|---|
| `initialize` | lsdocs | Starts the session: the project (with its output directory, `project.output_dir`, and any version request, `project.versioning`), the site, where its `.config/` is and the plugin's stash directory in; protocol version, capabilities and the settings files read out. |
| `initialized` | lsdocs | Notification, once every plugin has started: the collections this plugin writes that no configured plugin reads (`unread`), so it can skip them, and, when plugins declared output prefixes, the whole prefix (`output_prefix`) and the site as built (`site`, its `base_url` ending in the prefix), and, for a renderer, the node kinds that plugins draw (`drawn`, by markup). Requests follow. |
| `parse` | lsdocs | A file's path and text in, a document out. |
| `hook/document` | lsdocs | One hook on one document: the document (and the metadata it reads) in, the changed document, metadata and collection entries out. |
| `hook/project` | lsdocs | One hook, once, after everything it reads is complete: collection entries, new documents and diagnostics out. |
| `collection` | lsdocs | A complete collection, sent once to each plugin that reads it, before the first hook or render that reads it. |
| `render` | lsdocs | A document in, the output bytes (and any collection entries) out. |
| `draw` | lsdocs | Nodes of the kinds the plugin draws in, what stands for each out (see "Drawing nodes" below). |
| `host/render` | plugin | A renderer's request: nodes that plugins draw in, what stands for each out. |
| `host/parse` | plugin | Text and a file extension in (optionally a parser's name, a fragment context and where the text comes from), the document or fragment that parser makes out. |
| `command` | lsdocs | Runs one of the plugin's commands: its name, the arguments as given and the user's working directory in, the exit code out. Sent only over the `pipe` transport, after `initialized`, to a plugin started for it. |
| `shutdown`, `exit` | lsdocs | Ends the session. |
| `log`, `progress`, `diagnostics` | plugin | Notifications at any time. |
| `$/cancel` | either | Cancels a request. |

## Capabilities

| Capability | Says |
|---|---|
| `parse.extensions` | The file extensions the plugin parses. |
| `parse.builtins` | The directives and roles its format builds in, with their syntax. Another plugin that defines one of these names replaces it only with `override: true`. |
| `hooks` | The hooks the plugin runs: each one's `id`, `scope` (`document` or `project`), `stage` (`generate`, `draft`, `edit`, `layout`, then after render `index` and `audit`; each a barrier: a hook starts only once every hook of every earlier stage has finished on every document), its `priority` within the stage (0–999, lower first, default 500, left out at the default), the data items it `reads` and `writes`, and the `formats` it runs for, if not all. lsdocs orders every configured plugin's hooks by stage, then priority, then config order (see "Ordering" below). |
| `render.formats` | The output formats it writes: each one's `name`, its `markup` when that is another (`typst` for `pdf`), `separate` when its files go to a directory of their own, and `pages: false` when documents do not become a file each. |
| `render.reads`, `render.writes` | The collections its renderer reads (complete before it renders) and writes. |
| `max_concurrency` | How many requests it handles at once. |
| `cache` | That its results may be cached, and a key for any other input. |
| `output_prefix` | A folder the whole build is written under, such as a version (`2.1`); see "Output prefixes" below. |
| `commands` | The command-line tools it offers, each a `name` (lowercase letters, digits and `-`) and a one-line `summary`; run as `lsdocs <name> [args...]` (see [Plugin commands](../guide/configuration.md#plugin-commands)). A plugin that offers commands supports the `pipe` transport. |
| `defines` | The node kinds, directives and roles it defines, and the markups it draws a node kind in (`draws`). Parsers make `directive` and `role` nodes of the directives and roles; a hook reads them as `directive` and `role` items (see "Syntax extensions" in the specification). |

## Data items

What a hook reads and writes is a list of data items:

| Item | Means |
|---|---|
| `{"node": "<kind>"}` | Document-tree nodes of a kind; `"*"` for every kind. |
| `{"directive": "<name>"}`, `{"role": "<name>"}` | Directive or role nodes of that name; `"<domain>:*"` for a domain's roles. |
| `{"metadata": "<key>"}` | A document metadata key. |
| `{"collection": {"name": "...", "shape": ...}}` | A collection, with the shape of its entries. |
| `{"format": {}}` | The output format. A hook whose result depends on it reads it; the result of one that does not may serve several formats. Read-only. |
| `{"documents": {}}` | The documents themselves: a hook that writes it generates documents. Write-only: every hook from `draft` on is sent every page that has what it reads, generated ones included. |

What a hook reads filters the documents it is sent (a document hook
reading node kinds gets only the pages holding one), keys its cache, and
decides which collections it is sent. It does not order it.

## Stages

Every hook runs in a stage, which its declaration names (`stage`). The
stages run in this order:

| Stage | For |
|---|---|
| `generate` | Generating pages, and collecting what the generators need. |
| `draft` | Bringing content in: expanding placeholders, then collecting what pages hold. |
| `edit` | Rewriting content, checking references and resolving them. |
| `layout` | Presentation on the final tree. |
| `index` | After render: files that point into every page (project hooks only). |
| `audit` | After render: checks on what goes out (project hooks only). |

Each stage is a barrier: no hook of a stage starts on any document until
every hook of every earlier stage has finished on every document. That is
all a stage promises; what belongs in one is a convention, and does not
limit what a hook may write.

A page generated in `generate` reaches every hook of the later stages. A
project hook of a later stage before render may generate pages too: a
**late page**, such as a general index, made from what the other pages
hold. Every hook after it is sent the page; those before it are not.

## Formats

A build makes one [format](../guide/formats.md) or several at once. For
each, the hooks run, the format's renderer renders the documents, and the
`index` and `audit` hooks run, all in one session. Every request of a hook
or a renderer, and every `collection`, has a `format` (`name` and
`markup`). A collection belongs to its format: a plugin keeps it by both
names, as the requests of several formats come in any order.

A format's name has lowercase letters, digits and `-`, and starts with a
letter. A renderer whose format is one book says `pages: false`: its
results need no output, and it writes the book in an `index` hook, from
the entries its results have.

## Drawing nodes

A plugin says in `defines.nodes` which markups it draws a kind in:
`{"name": "custom:button", "draws": ["html"]}`. While a renderer renders a
document, it sends lsdocs the nodes of the kinds in `initialized.drawn`
with `host/render`. lsdocs asks the plugins with `draw`, one request for
each plugin, and the answer has, for each node, the list of nodes that
stand for it. What the plugin draws is in `raw` nodes of that markup, and
the nodes between them, usually the node's children, are left to the
renderer. If there are more nodes among those that plugins draw, lsdocs
has them drawn before it answers.

The answer also has what the plugins reported and the files they read. The
renderer adds both to its own result (the SDKs do it), so that the page is
made again when one of those files changes. A plugin may not send
`host/render` or `host/parse` while it draws.

## Ordering

Hooks run in this order:

1. **Stage**: an earlier stage first (see [Stages](#stages)).
2. **Priority** within a stage: lower first.
3. **Config order** of their plugins.
4. The plugin's own order of its hooks.

The SDKs name five priorities; the wire carries the number:

| Name | Priority |
|---|---|
| `first` | 100 |
| `early` | 300 |
| `normal` | 500 (the default) |
| `late` | 700 |
| `last` | 900 |

These are errors at startup: a priority above 999; a hook that reads
`{"documents": {}}`; a hook that reads a collection but is ordered
before a hook that writes it (in one stage, a reader at the same
priority as the writer of another configured plugin, or another
instance of the same plugin, counts too).

A document hook does not wait for a project hook before it in its stage
unless it reads what the project hook writes, or the project hook
generates pages: every later document hook of a generator's stage
waits for it.

## Collections

A collection is a named list of entries that any plugin may write and
any plugin may read. lsdocs stamps each entry with who wrote it
(`from`) and the document it came from (`source`), and hands a reader
the whole collection once every writer has run. A writer and a reader
agree on the shape of an entry, not on each other: at startup lsdocs
checks that every writer's shape provides every reader's, and warns of a
collection nobody reads. `lsdocs shapes` lists each collection's writers
and readers with their shapes.

Two collections are lsdocs's own: `pages` (one entry per rendered page,
which `index` and `audit` hooks read) and `files` (`{path, content}` entries
lsdocs writes into the output directory). A file's content is bytes, or
a path in the plugin's **stash**, a directory lsdocs gives each plugin
for files too large to send. It is the same for every format, so a file
that differs between them needs a name of its own in each. A `files` entry with `base: "outside"` is
written outside the build's output prefix (below).

## Output prefixes

A plugin may declare an `output_prefix` capability at `initialize`: a
folder that the whole build is written under. The `versions` plugin
declares the version being built, so `lsdocs build version 2.1` writes
the site to `site/2.1/`; a translation plugin could declare `fr`.
Prefixes are joined in config order, the first outermost (`fr/2.1/`).
lsdocs then:

- writes every page, copied file and `files` entry under the whole
  prefix; `pages` paths stay relative to it;
- sends `initialized` with the whole prefix (`output_prefix`) and the
  site as built (`site`, its `base_url` ending in the prefix and `/`): a
  plugin that builds URLs uses this site, not `initialize`'s;
- writes a `files` entry with `base: "outside"` relative to the folder
  its writer's own prefix sits in (next to `2.1/`), which is how
  `versions.json` and alias folders are written; a plugin without a
  prefix of its own cannot write one (an error diagnostic);
- keeps what it wrote per prefix, so building `2.0` after `2.1` deletes
  nothing of `2.1`'s.

`lsdocs build version VERSION` sends every plugin a **version request**,
`project.versioning` (`{aliases, default, title}`, what was given), and
sets `project.version`. It names no plugin: after startup, lsdocs checks
that some plugin declared a prefix equal to the version, and fails the
build otherwise. A plugin that builds versions declares that prefix from
`project.version` and reads the request; one that does not ignores it.
The SDKs declare a prefix with `Plugin::output_prefix` (Rust) and read
the adjusted site and prefix from `Context::site()` and
`Context::output_prefix()`.
