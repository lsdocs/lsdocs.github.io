---
title: JavaScript
nav_order: 3
---

# Plugins in JavaScript

The `@lsdocs/plugin` package defines a plugin and its hooks (its API reference: [`@lsdocs/plugin`](https://lsdocs.github.io/lsdocs-plugin-sdk/),
generated from its type declarations). Types for every param, result and node are included, for
TypeScript or type-checked JavaScript:

```js
const { definePlugin, Node, Scope, Stage } = require('@lsdocs/plugin')

const plugin = definePlugin({ name: 'shout', version: '0.1.0' })

plugin.hook(
  { id: 'shout', scope: Scope.DOCUMENT, stage: Stage.LAYOUT, reads: [Node.TEXT], writes: [Node.TEXT] },
  (params) => {
    for (const node of params.document.children) {
      if (node.type === 'text') node.value = node.value.toUpperCase()
    }
    return params.document
  },
)

if (require.main === module) plugin.main()
```

Use it from the project's configuration, with the command that starts it:

```toml
[[plugins]]
name = "shout"
command = ["node", "shout.js"]
```

lsdocs runs the command in the project directory; a published package's
bin works too (`["npx", "lsdocs-shout"]`).

`plugin.main()` is the program's command line: no arguments (or
`run-plugin`) serve the plugin, `--version` prints its version and the
protocol's, and `--help` lists its commands.

## Commands

A command is a command-line tool the plugin offers, run as
`lsdocs <name> [args...]` in a project that uses the plugin (see
[Plugin commands](../guide/configuration.md#plugin-commands)), or as
`node shout.js <name> [args...]` anywhere:

```js
const fs = require('node:fs')
const path = require('node:path')

plugin.command('count', 'Count the words in the files given', (args, cwd, ctx) => {
  for (const name of args) {
    console.log(name, fs.readFileSync(path.resolve(cwd, name), 'utf8').split(/\s+/).length)
  }
  return 0 // the exit code
})
```

Its handler gets the arguments untouched, the user's working directory
(resolve paths against it: under lsdocs the plugin runs in the project
directory) and the context, may read stdin and write to stdout, and returns the
exit code. Command names are lowercase letters, digits and `-`, starting
with a letter. `testing.runCommand(argv, name, args)` runs one in the
plugin program `argv` as lsdocs does, and resolves to its exit code and
output.

## Hooks

`plugin.hook(declaration, handler)` adds a hook. The declaration has an
`id`, a `scope` (`Scope.DOCUMENT` or `Scope.PROJECT`), a `stage`, and
says what the hook reads and writes, always (`[]` for nothing): `Node`
kinds, `custom(kind)`, `directive(name)`, `role(name)` (`role('py:*')`
for a domain), `metadata(key)`, `new Collection(name, shape)`,
`ALL_NODES` and `DOCUMENTS` (write-only: a hook that writes it
generates pages); data items as plain objects (`{ node: 'heading' }`)
work too. `priority` orders it within its stage: a number from 0 to 999,
lower first, 500 if left out, or one of `Priority.FIRST`, `EARLY`,
`NORMAL`, `LATE` and `LAST` (100 to 900). `Stage.GENERATE` is the stage
for generating pages.

A document hook that writes no node kind returns `{ metadata, entries }`
(returning a document is an error, and a type error in TypeScript); one
that writes a node kind returns the document; a project hook returns
`{ entries, documents }`. The definition may also have `parse`
(`{ extensions, directives, roles, handler }`, `directives` and `roles`
being what the format builds in) and `render` (`{ formats, reads,
writes, handler }`); `plugin.defines({ nodes, directives, roles })`
declares definitions. Handlers may be `async`. `maxConcurrency` lets
several requests run at once. The context has `ctx.project` (directory
and source files), `ctx.site` (title and base URL, ending in the build's output prefix when
there is one), `ctx.config` and
`ctx.settings`, and `ctx.log`, `ctx.progress` and `ctx.diagnostic`.

## Collections

`entries` maps each collection the hook writes to a list of values;
`ctx.entries(handle)` reads one it declares in `reads` (`{ from, source,
value }` each, stamped by lsdocs), and `ctx.isUnread(handle)` says
whether nobody reads one it writes. Files go into the site as entries of
`FILES` (`{ path, content }`, `content` being `{ bytes }` or what
`ctx.stash.write(path, data)` returns); rendered pages arrive in
`PAGES`, for `index` and `audit` hooks.

## Drawing nodes

A plugin that makes a `custom` node says how it looks
(see [Draw a node](index.md#draw-a-node)):

```js
plugin.defines({ nodes: ['custom:keys'] })

plugin.draw({ kind: 'keys', markups: ['html'] }, ({ node }) => [
  '<kbd>', ...(node.children ?? []), '</kbd>',
])
```

The handler also gets the `format` (`name` and `markup`) and the document's
`source` path. It returns nothing to leave the node to the renderer, or
`{ nodes, files, diagnostics, dependencies }` to add the files that the
nodes name and those it read. Escape the text you write yourself.

A hook that is for some formats only says so with `formats: ['html']`, and
one whose result depends on the format has `FORMAT` in its `reads`;
`ctx.format` then has it.

## Settings

`configFiles: ['acme/{name}/settings.toml']` names the files the plugin
reads its settings from, under the site's `.config/` (`{name}` is its
name in `lsdocs.toml`); they are read when the session starts, and
`ctx.settings` maps each to its text (null if missing), for the plugin to
parse.

## Testing

`@lsdocs/plugin/testing` calls handlers in-process, as lsdocs would:
`parse(plugin, source, text)`, `hookDocument(plugin, id, document)`,
`hookProject(plugin, id)`, `render(plugin, document)` and
`draw(plugin, nodes)`, each returning
the result and the events the handler sent (`collections` and `stash` in
the options deliver entries and set the stash). `run(plugin, documents)`
runs every hook, delivering collections between them.
