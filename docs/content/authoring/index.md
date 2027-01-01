---
title: Writing plugins
nav_order: 3
---

# Writing plugins

A build parses every source file into a document tree, runs the
plugins' **hooks** on the trees, renders each document, and writes the
output. A plugin takes part in any of these:

- A **parser** turns a source file into a document tree. It handles
  files by extension.
- A **hook** changes documents or gathers data from them. A `document`
  hook runs once per document; a `project` hook runs once, when
  everything it reads is complete, and may generate documents.
- A **renderer** turns each document into an output file of its
  [format](../guide/formats.md).

Each hook runs in a **stage**. The stages run in this order, and each
is a barrier: no hook of a stage starts on any document until every
hook of every earlier stage has finished on every document.

| Stage | What belongs in it | Example |
|---|---|---|
| `generate` | Generating pages, from the source pages, settings or the environment. | A page for each release in a changelog (500), then sphinx-addons leaves out what `only` hides (600), and apidoc reads what the pages document (700). |
| `draft` | Bringing content in: expanding placeholders; then collecting what pages hold. | apidoc places doc comments (500), extras expands tab sets and buttons, in doc comments too (600), then sphinx-addons collects labels and index entries (700). |
| `edit` | Checking references and turning them into links. | transform-links resolves cross-references. |
| `layout` | Presentation on the final tree. | transform-nav builds the site navigation. |
| *(render)* | Each page is rendered. | |
| `index` | Files that point into every page (project hooks only). | A sitemap of every page. |
| `audit` | Checks on what goes out (project hooks only). | A report of page sizes. |

That ordering is all a stage promises. Its name says what work belongs
in it, by convention; it does not limit what a hook may write. A hook in
`layout` may still add a link, say, but then no `edit` hook sees it.

Generate pages in `generate`, so that every later hook sees them. A
generated page then reaches every hook of the later stages, and the
hooks of its own stage at a higher priority than the generator: at the
default priority, a generated page may hold apidoc's directives. A page
made from what the others hold, such as a general index or a glossary,
is generated late: by a project hook of `draft`, `edit` or `layout`, once
what it reads is collected (sphinx-addons generates `genindex` in `draft`,
at 800). Hooks before it do not see it. A sitemap is no page: it is a
file, written in `index`.

Within a stage, hooks run by **priority**: a number from 0 to 999,
lower first, 500 if a hook gives none. The SDKs name five: `FIRST`
(100), `EARLY` (300), `NORMAL` (500), `LATE` (700) and `LAST` (900).
Hooks at the same priority run in the order their plugins are
configured. Choose by what a hook needs to have happened before it:

| Stage | `EARLY` | `NORMAL` | `LATE` and after |
|---|---|---|---|
| `generate` | inputs a generator needs (scanning the source pages) | generators | |
| `draft` | | expanding placeholders | hooks that read what the expansions produced: collectors of what pages hold, then late pages made from it |
| `edit` | rewriting content (roles and directives into nodes) | | reading final text (titles, headings, inventories), then resolving references against what was collected |
| `layout` | | presentation | |

Each hook also declares what it **reads** and what it **writes**: node
kinds, directives and roles, metadata keys, collections, or new
documents. Reads decide which documents a hook is sent and when a
project hook may run; they do not order hooks. A hook that reads a
collection must come after every hook that writes it, by stage or
priority, or lsdocs refuses to start. `lsdocs build --graph` prints the
order.

## Collections

Plugins share data through **collections**: a named list of entries,
each of a declared **shape**, that any plugin may write and any may
read. lsdocs gathers every writer's entries, stamps each with its writer
and the document it came from, and hands each reader the whole
collection once it is complete. Writer and reader agree on the shape of
an entry, never on each other: lsdocs checks at startup that every
writer's shape provides what every reader's expects.

Say a plugin adds icons: a `layout` hook finds the icons each page
uses and writes their names to a collection `icons`; a `project` hook
reads `icons`, writes each icon's SVG to lsdocs's `files` collection
(the output directory) and a stylesheet entry to `html-assets`, which
render-html links from every page. Another plugin can read `icons` too,
or write to it.

Two collections are lsdocs's: `pages`, one entry per rendered page (for
`index` and `audit` hooks), and `files`, the files to write. `lsdocs shapes`
lists every collection of a project, with its writers, readers and
shapes.

Plugins written as programs talk to lsdocs over their standard input and
output (or a pipe) with MessagePack messages. The SDKs for
[Rust](rust.md), [Python](python.md) and [JavaScript](node.md) handle
that, so a plugin is a handful of functions; in [any other
language](other-languages.md), the [protocol](../reference/protocol.md) is
small enough to implement directly.

## The document tree

Every parser produces the same kind of tree (see the
[document tree reference](../reference/document-tree.md)): a document with
a `source` path, `metadata` (front matter), and `children`, a list of
nodes. Each node is a map with a `type` (`section`, `paragraph`, `text`,
`link`, ...) and the fields of that type; most have `children`. Content
under a title is a `section` whose first child is the title's `heading`.

A directive or role a plugin defines reaches it as a `directive` or
`role` node, with its name, argument, options and content as written.
What has no node type of its own is a `custom` node with a `kind` and
free-form `attrs`: a hook can turn a `mermaid` directive into a `custom`
node of kind `mermaid`, and [say how it looks](#draw-a-node). A hook reads the
items it looks at, such as `{"node": "heading"}` or
`{"directive": "mermaid"}`: lsdocs sends it only documents containing
one.

## Draw a node

No renderer knows a `custom` node of your plugin. It shows its children,
and warns about one that has none. So a plugin that makes a node also
draws it: it defines the kind, and gives a function that returns what
stands for a node of it in a markup, such as `html`. That is a list of
text in that markup, which goes to the output as it is, and of nodes, which
the renderer draws as any other. The node's children are usually among
them, so that a link or a picture in the node needs no work of yours.

Escape what you write into the text: an attribute may hold `<` or `"`. For
a markup you do not draw, or a node you leave alone, the children are
shown. A theme of `render-html` may have
[a template](../guide/themes.md#drawing-nodes) for the kind, which is then
used in place of your drawing.

The pages for [Rust](rust.md#drawing-nodes),
[Python](python.md#drawing-nodes) and [JavaScript](node.md#drawing-nodes)
have an example.

## Formats

A build may make several [formats](../guide/formats.md) at once. Hooks run
for each, and a collection holds the entries of one format. Two things in a
hook's declaration are about them:

- `formats`: the formats the hook runs for, if not all. A hook that writes
  a file for websites, such as a sitemap, is for `html`.
- The data item for the format, among what it reads: for a hook whose
  result depends on the format, which it may then ask for. lsdocs may use
  the result of any other hook for several formats, so it runs once.

Keep what your hook finds in collections, not in variables of the
plugin: requests for several formats come in any order.

## What lsdocs does for you

- **Ids.** After parsing, every section without an id gets one from its
  title, unique in the document. Parsers set only the ids authors wrote.
- **Links.** A link to another document by its relative path gets a
  `target` naming the document (and anchor); renderers use it to link to
  the output. `transform-links` checks links and resolves cross-references against
  the `link-targets` collection.
- **Order and parallelism.** Documents are processed in parallel, up to
  the plugin's `max_concurrency` requests at once, but results are
  gathered in source order, so builds are reproducible.
- **Caching.** A plugin whose output depends only on its input, the site
  settings and its options can say so; lsdocs then reuses its results
  across builds.

## Diagnostics

Every result may carry diagnostics: a severity (`error` fails the build,
`warning`, `info`, `hint`), a message, and where the problem is (the
source file and a byte span in it). In a result about a document, give the
span of a node as it is: lsdocs knows which file it is in, even if another
plugin brought the node in from a source file. The edits of a fix leave out
the span's `source`. Report problems with the content this
way; fail the request only when the plugin itself cannot go on.

## Settings

A plugin reads its own settings, from files under the site's `.config/`
directory, in any format: lsdocs tells it where that directory is and
the plugin's name in `lsdocs.toml` when it starts (with the site's
title, base URL, directories and file list), and the plugin says which
files it read, so lsdocs can tell when they change. The recommended
layout is `.config/<vendor>/<name>/`, as lsdocs' own plugins use
`.config/lsdocs/<name>/settings.toml`. Read paths in settings relative to
the project directory (`project.root`), not the working directory.
