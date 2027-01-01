---
title: Rust
nav_order: 1
---

# Plugins in Rust

The `lsdocs-plugin-sdk` crate has the builders, the document types and the
protocol (its API reference: [`lsdocs_plugin_sdk`](https://lsdocs.github.io/lsdocs-plugin-sdk/),
generated from its source). Declare hooks with `Hook`, implement a
`Parser` or `Renderer` if the plugin has one, put them in a `Plugin`, and
hand it to `lsdocs_plugin_sdk::main`:

```rust
use lsdocs_plugin_sdk::doctree::{Document, Node};
use lsdocs_plugin_sdk::protocol::Stage;
use lsdocs_plugin_sdk::{Context, DocumentOutput, Hook, Kind, Plugin, PluginResult, Rewrite, RewriteDocument};

struct Shout;

impl RewriteDocument for Shout {
    async fn run(
        &self,
        doc: &mut Document,
        _out: &mut DocumentOutput<Rewrite>,
        ctx: &Context,
    ) -> PluginResult<()> {
        ctx.info("shouting").await;
        for node in &mut doc.children {
            if let Node::Text(text) = node {
                text.value = text.value.to_uppercase();
            }
        }
        Ok(())
    }
}

fn main() -> std::process::ExitCode {
    let shout = Hook::document("shout", Stage::Layout)
        .reads_nodes([Kind::Text])
        .writes_nodes([Kind::Text]);
    lsdocs_plugin_sdk::main(Plugin::new("shout", "0.1.0").hook(shout, Shout))
}
```

Build it and point the project at the program:

```toml
[[plugins]]
name = "shout"
command = ["target/release/shout"]
```

`lsdocs_plugin_sdk::main` is the program's command line: no arguments
(or `run-plugin`) serve the plugin, `--version` prints its version and
the protocol's, and `--help` lists its commands.

## Commands

A command is a command-line tool the plugin offers, run as
`lsdocs <name> [args...]` in a project that uses the plugin (see
[Plugin commands](../guide/configuration.md#plugin-commands)), or as
`shout <name> [args...]` anywhere:

```rust
let plugin = Plugin::new("shout", "0.1.0").command(
    "count",
    "Count the words in the files given",
    |args: Vec<String>, cwd: PathBuf, _: &Context| {
        for name in &args {
            let text = std::fs::read_to_string(cwd.join(name)).unwrap_or_default();
            println!("{name} {}", text.split_whitespace().count());
        }
        0 // the exit code
    },
);
```

Its handler gets the arguments untouched, the user's working directory
and the context, may read stdin and print to stdout, and returns the
exit code. Command names are lowercase letters, digits and `-`, starting
with a letter. `testing::command_over_pipe(program, params)` runs one in
a plugin program as lsdocs does, and returns its exit code and output.

## Hooks

`Hook::document(id, stage)` and `Hook::project(id, stage)` start a
declaration; its builder methods say what the hook reads
(`reads_nodes`, `reads_custom`, `reads_directive`, `reads_role`,
`reads_metadata`, `reads(&collection)`) and writes (`writes_nodes`,
`writes_custom`, `writes_directive`, `writes_role`, `writes_all_nodes`,
`writes_metadata`, `writes(&collection)`, `writes_documents`), plus
`priority(n)`, its order within its stage (0 to 999, lower first, 500
by default; `Priority::FIRST`, `EARLY`, `NORMAL`, `LATE` and `LAST` name
100 to 900). What it writes decides the trait its
handler implements, so a handler that does more than its hook declares
does not compile:

| Hook | Handler | May change |
|---|---|---|
| `Hook::document` writing no node | `InspectDocument` | metadata, collection entries |
| `Hook::document` writing nodes | `RewriteDocument` | the document too |
| `Hook::project` | `RunProject` | collection entries, new documents |

## Collections

A `Collection<T>` is a typed handle on a collection; `T` derives
`Shape` (and serde's traits), and the hook's declaration carries that
shape. `out.add(&C, entry)` writes an entry; `ctx.entries(&C)` reads
the whole collection, each entry with who wrote it (`from`), the
document it came from (`source`) and its `value`. Another plugin reads
the same collection with a type of its own: only the fields it names
must be there.

```rust
use lsdocs_plugin_sdk::hooks::{
    Collection, DocumentOutput, Hook, InspectDocument, ProjectOutput, RunProject,
};
use lsdocs_plugin_sdk::doctree::Document;
use lsdocs_plugin_sdk::protocol::Stage;
use lsdocs_plugin_sdk::{Context, Kind, Plugin, PluginResult, Shape};
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Shape)]
struct NavEntry {
    title: String,
}

const NAV_ENTRIES: Collection<NavEntry> = Collection::new("nav-entries");
const NAV_TREE: Collection<Vec<String>> = Collection::new("nav-tree");

struct Entries;

impl InspectDocument for Entries {
    async fn run(&self, doc: &Document, out: &mut DocumentOutput, _ctx: &Context) -> PluginResult<()> {
        out.add(&NAV_ENTRIES, NavEntry { title: doc.title().unwrap_or_default() })
    }
}

struct Tree;

impl RunProject for Tree {
    async fn run(&self, out: &mut ProjectOutput, ctx: &Context) -> PluginResult<()> {
        let entries = ctx.entries(&NAV_ENTRIES)?;
        out.add(&NAV_TREE, entries.iter().map(|e| e.value.title.clone()).collect())
    }
}

struct Apply;

impl InspectDocument for Apply {
    async fn run(&self, _doc: &Document, out: &mut DocumentOutput, ctx: &Context) -> PluginResult<()> {
        let tree = ctx.entries(&NAV_TREE)?;
        out.set_metadata("nav", tree.first().map(|e| &e.value))
    }
}

let plugin = Plugin::new("transform-nav", "1.0.0")
    .hook(
        Hook::document("entries", Stage::Layout)
            .reads_nodes([Kind::Section])
            .reads_metadata(&["title"])
            .writes(&NAV_ENTRIES),
        Entries,
    )
    .hook(
        Hook::project("tree", Stage::Layout)
            .reads(&NAV_ENTRIES)
            .writes(&NAV_TREE),
        Tree,
    )
    .hook(
        Hook::document("apply", Stage::Layout)
            .reads(&NAV_TREE)
            .writes_metadata(&["nav"]),
        Apply,
    );
```

`ctx.is_unread(&C)` says when no configured plugin reads a collection,
so a hook can skip building its entries. `lsdocs shapes --rust` prints a
`#[derive(Shape)]` type for every collection of a project, to read one
another plugin writes.

**Files.** A hook writes output files as entries of `lsdocs_plugin_sdk::FILES`
(`{path, content}`). For content too large to send, `ctx.stash().write(path, bytes)`
writes it to the plugin's stash directory and returns the `File` to put
in the entry; `ctx.stash().read(&file)` reads one back. The stash is the
same for all [formats](../guide/formats.md): give a file that differs
between them a name of its own in each, such as one with the format's
name.

## Drawing nodes

A plugin that makes a `custom` node says how it looks
(see [Draw a node](index.md#draw-a-node)) with a `Draw` for its kind:

```rust
use lsdocs_plugin_sdk::doctree::{Custom, Node};
use lsdocs_plugin_sdk::draw::{Draw, Drawing};
use lsdocs_plugin_sdk::protocol::{Defines, NodeDefinition};
use lsdocs_plugin_sdk::{Context, Plugin, PluginResult};

/// `custom:keys`: its children, as keys of a keyboard.
struct Keys;

impl Draw for Keys {
    async fn draw(
        &self,
        node: &Custom,
        out: &mut Drawing,
        _ctx: &Context,
    ) -> PluginResult<Option<Vec<Node>>> {
        let mut nodes = vec![out.raw("<kbd>")];
        nodes.extend(node.children.iter().cloned());
        nodes.push(out.raw("</kbd>"));
        Ok(Some(nodes))
    }
}

let plugin = Plugin::new("keys", "1.0.0")
    .defines(|_| Defines {
        nodes: vec![NodeDefinition {
            name: "custom:keys".into(),
            ..NodeDefinition::default()
        }],
        ..Defines::default()
    })
    .draw("keys", &["html"], Keys);
```

`out.format()` is the format, for a kind drawn in several markups. `None`
leaves the node to the renderer. `lsdocs_plugin_sdk::html::escape` escapes
text for HTML.

A hook that is for some formats only says so with `formats(&["html"])`, and
one whose result depends on the format with `reads_format()`; `ctx.format()`
then has it.

## Parsers and renderers

- `Parser`: `extensions()` (without the dot), `builtins()` (the
  directives and roles the format builds in; none by default) and
  `parse(params, ctx)`, which gets the file's `source` path and `text`
  and returns a `ParseResult` (the document and diagnostics).
- `Renderer`: `formats()` and `render`, returning the output bytes and
  their file extension. The document it gets has what plugins draw in the
  place of their nodes, and `ctx.drawn_files()` are the files that names. `reads()` and `writes()` name the collections it
  reads (complete before it renders) and writes to.

The `Context` gives the project (`ctx.project()`: its directory and
source files), the site (`ctx.site()`: title and base URL, the base URL ending in the
build's output prefix, such as a version's folder, when there is one), where
settings are (`ctx.config()`: the `.config/` directory and the plugin's
name) and the
plugin's settings (`ctx.settings()`), and sends logs (`ctx.info(...)`),
progress and diagnostics to lsdocs while a request runs.

Settings are read once, when the session starts, by a loader the plugin
registers with `Plugin::settings`; it returns them with the files it read.
`lsdocs_plugin_sdk::config` has loaders for TOML:

```rust
use lsdocs_plugin_sdk::config;

// `.config/acme/<name>/settings.toml`, any keys:
Plugin::new("shout", "0.1.0")
    .settings(|c| config::toml_file(c, &format!("acme/{}/settings.toml", c.name)))
// lsdocs' layout (`lsdocs/<name>/settings.toml`), only these keys:
//  .settings(|c| config::settings_toml_keys(c, &["depth"]))
```

`Plugin::cacheable()` lets lsdocs cache results that depend only on the
request, the site settings and the plugin's settings files; `cache_key`
covers other inputs, such as a template file.

## Testing

`lsdocs_plugin_sdk::testing` runs a plugin without lsdocs:
`testing::run_hooks(&plugin, documents)` runs its hooks on the documents
the way lsdocs does and returns them, and `testing::run` also returns
the entries each collection got (`run.entries("nav-entries")`).
`testing::context` makes a `Context` for calling `parse` or `render`
directly.
