---
title: Editor support
nav_order: 10
---

# Editor support

`lsdocs lsp` is a language server: it speaks the Language Server
Protocol (3.17) over stdio, so any editor with an LSP client can use it.
For the documents you open, it

- shows parser problems and lint findings as you type, and the build's
  problems (broken links, unknown labels) when you save;
- offers lint fixes as code actions, one by one, or all safe ones at
  once;
- completes directive, role and option names;
- shows what a directive or role does when you hover over its name;
- goes to the target of a cross-reference.

The diagnostics are the ones `lsdocs lint` lists, and the build's
problems besides (see [Getting started](getting-started.md)). The
directives and roles it knows are the ones your project's plugins
declare, so a plugin's directives complete as soon as the plugin is in
`lsdocs.toml`.

## Starting it from an editor

The editor starts `lsdocs lsp` itself and talks to it over stdin and
stdout; `lsdocs` must be on its `PATH`. A VS Code extension is coming
separately. In Neovim (0.11 or later):

```lua
vim.lsp.config("lsdocs", {
  cmd = { "lsdocs", "lsp" },
  filetypes = { "rst", "markdown" },
  root_markers = { "lsdocs.toml" },
})
vim.lsp.enable("lsdocs")
```

Other editors take the same three things: the command, the file types
your parsers handle, and `lsdocs.toml` as the project's root marker.

The server logs to stderr (as the other commands do; `LSDOCS_LOG` sets
the filter), and sends its warnings and errors to the editor too.

## Projects

Each document belongs to the project of the nearest `lsdocs.toml` in
its directory or above. The server starts that project's plugins when
the first of its documents opens, so one editor window can hold several
projects side by side. Projects inside other projects are not
supported: a document belongs to the nearest one only.

A change to `lsdocs.toml` or to a plugin's settings under `.config/`
restarts the project's plugins and rebuilds it, as `lsdocs serve` does.
A problem in the config is shown on `lsdocs.toml` (and as a message)
until it is fixed; the server keeps running meanwhile.

## As you type and on save

- **As you type**, the document you are editing is parsed again from
  the editor's text, unsaved changes included, and its parser problems
  and lint findings are updated. Build problems from the last save stay,
  moved along with your edits; one whose text you edited is dropped
  until the next save.
- **On save**, and when the server starts, the whole project is built
  (without writing any output), and every document's diagnostics are
  updated from that build. Documents with no problems left are cleared.
  A save during a build starts one more build after it.

Source documents get both kinds. Other files the build reports on get
the build's diagnostics only, on save: doc comments in code (a
docstring's broken links, and its lint findings with their fixes) and
files that are included into documents but are not documents themselves,
which are never parsed on their own. The build reads these files as they
are saved; its diagnostics are shown where the text is in the editor.

## Code actions

Each fix of a diagnostic is a quick fix in the editor. When a document
has safe fixes, one more action, "Fix all safe lint problems", applies
them all, as `lsdocs lint --fix` does; its kind is
`source.fixAll.lsdocs`, so an editor can run it on save.

## Known limitations

- The editor's unsaved text goes to lsdocs only: a plugin that reads
  files itself (such as reStructuredText's `include`) sees the saved
  file.
- A new file joins its project when it is first saved.
- Go to definition is as fresh as the last save: positions in a
  document edited since are not mapped through the edits.
- A document opened before its `lsdocs.toml` exists stays outside any
  project until it is opened again.
- Requests are answered in order, and cancelling one has no effect.
- When the editor does not watch files for it, the server checks the
  config files itself every second. When the editor does, paths go to
  it as glob patterns unescaped: a `[`, `{` or `*` in a path is read as
  a pattern.

## For plugin authors: descriptions

Completion menus and hover show a directive's or role's
**description**: Markdown saying what it does. Declarations take an
optional `description`, and so do a directive's
options, written as an object in place of the option's kind:

```json
{
  "name": "note",
  "content": "blocks",
  "options": {
    "class": "value",
    "collapsed": { "kind": "flag", "description": "Start folded." }
  },
  "description": "A side note, set apart from the text."
}
```

A role takes a `name` and a `description`. The SDKs take the same
fields where you declare a parser's built-in directives and roles or a
plugin's `defines` (see [Python](../authoring/python.md),
[Rust](../authoring/rust.md) and [Node.js](../authoring/node.md)); the
fields are in [Syntax extensions](../reference/wire.md#syntax-extensions).
Without a description, the editor shows the name and its detail line
alone (a directive's arguments and content, what an option takes).
