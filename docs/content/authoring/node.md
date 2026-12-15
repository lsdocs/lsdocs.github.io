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

if (require.main === module) plugin.serve()
```

Use it from the site's configuration:

```toml
[[plugins]]
name = "shout"
runtime = "node"
entry = "shout.js"
```

lsdocs runs it as `node shout.js` (set `LSDOCS_NODE` to use another
Node.js).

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

`configFiles: ['acme/{name}/settings.toml']` names the files the plugin
reads its settings from, under the site's `.config/` (`{name}` is its
name in `lsdocs.toml`); they are read when the session starts, and
`ctx.settings` maps each to its text (null if missing), for the plugin to
parse.

## Testing

`@lsdocs/plugin/testing` calls handlers in-process, as lsdocs would:
`parse(plugin, source, text)`, `hookDocument(plugin, id, document)`,
`hookProject(plugin, id)` and `render(plugin, document)`, each returning
the result and the events the handler sent (`collections` and `stash` in
the options deliver entries and set the stash). `run(plugin, documents)`
runs every hook, delivering collections between them.
