---
title: Python
nav_order: 2
---

# Plugins in Python

The `lsdocs-plugin` package (`import lsdocs_plugin`) registers handlers
by decorator (its API reference: [`lsdocs_plugin`](https://lsdocs.github.io/lsdocs-plugin-sdk/)
and `lsdocs_plugin.testing`, generated
from its source). Each handler gets the request's params, as dicts shaped like
the protocol, and a context:

```python
from lsdocs_plugin import Node, Plugin, Scope, Stage

plugin = Plugin("shout", "0.1.0")

@plugin.hook("shout", scope=Scope.DOCUMENT, stage=Stage.LAYOUT,
             reads=[Node.TEXT], writes=[Node.TEXT])
def shout(params, ctx):
    doc = params["document"]
    for node in doc["children"]:
        if node["type"] == "text":
            node["value"] = node["value"].upper()
    return doc

if __name__ == "__main__":
    plugin.main()
```

Use it from the project's configuration, with the command that starts it:

```toml
[[plugins]]
name = "shout"
command = ["uv", "run", "shout.py"]
```

lsdocs runs the command in the project directory. Any command that
starts the plugin works: `["python", "shout.py"]`, a package's entry
point (`["uv", "run", "shout"]`), or a published package
(`["uvx", "lsdocs-shout"]`).

`plugin.main()` is the program's command line: no arguments (or
`run-plugin`) serve the plugin, `--version` prints its version and the
protocol's, and `--help` lists its commands.

## Commands

A command is a command-line tool the plugin offers, run as
`lsdocs <name> [args...]` in a project that uses the plugin (see
[Plugin commands](../guide/configuration.md#plugin-commands)), or as
`python shout.py <name> [args...]` anywhere:

```python
import os

@plugin.command("count", "Count the words in the files given")
def count(args, cwd, ctx):
    for name in args:
        with open(os.path.join(cwd, name)) as f:
            print(name, len(f.read().split()))
    return 0  # the exit code
```

Its handler gets the arguments untouched, the user's working directory
(resolve paths against it: under lsdocs the plugin runs in the project
directory) and the context, may read stdin and print to stdout, and returns the
exit code. Command names are lowercase letters, digits and `-`, starting
with a letter. `testing.run_command(argv, name, args)` runs one in the
plugin program `argv` as lsdocs does, and returns its exit code and
output.

## Handlers

| Decorator | Handles |
|---|---|
| `@plugin.parse(extensions=["txt"], directives=..., roles=...)` | Parsing; return the document, or `{"document", "diagnostics"}`. `directives` and `roles`: what the format builds in. |
| `@plugin.hook(id, scope=..., stage=..., reads=[...], writes=[...])` | A hook: `Scope.DOCUMENT` (once per document; return the document, or `{"document", "metadata", "entries", "diagnostics"}`) or `Scope.PROJECT` (once; return `{"entries", "documents", "diagnostics"}`). `priority=` orders it within its stage: 0 to 999, lower first, `Priority.NORMAL` (500) by default; `Priority.FIRST`, `EARLY`, `LATE` and `LAST` name 100, 300, 700 and 900. |
| `@plugin.draw(kind, markups=["html"])` | How a node kind looks (see [Drawing nodes](#drawing-nodes)). |
| `@plugin.render(formats=["html"], reads=..., writes=...)` | Rendering; return a `str` or `bytes`. `reads` and `writes`: the collections the renderer uses. |

A hook declares what it reads and writes, always (`[]` for nothing):
`Node` kinds, `Custom`, `Directive`, `Role` (`Role("py:*")` for a
domain), `Metadata`, `Collection(name, shape)`, `ALL_NODES` and
`DOCUMENTS`; data items as dicts (`{"node": "heading"}`) work too.

## Collections

A result's `"entries"` maps each collection the hook writes to a list
of values; `ctx.entries(name)` reads one the hook declares in `reads`,
each entry a `{"from", "source", "value"}` stamped by lsdocs, and
`ctx.is_unread(name)` says whether nobody reads one it writes:

```python
shape = {"record": {"n": "integer"}}

@p.hook(
    "count",
    scope=Scope.DOCUMENT,
    stage=Stage.EDIT,
    reads=[],
    writes=[{"collection": {"name": "counts", "shape": shape}}],
)
def count(params, ctx):
    return {"entries": {"counts": [{"n": len(params["document"]["children"])}]}}

@p.hook(
    "sum",
    scope=Scope.PROJECT,
    stage=Stage.EDIT,
    reads=[{"collection": {"name": "counts", "shape": shape}}],
    writes=[],
)
def total(params, ctx):
    n = sum(e["value"]["n"] for e in ctx.entries("counts"))
    return {"diagnostics": [{"severity": "info", "message": str(n)}]}
```

Files go into the site as entries of `FILES` (`{"path", "content"}`,
`content` being `{"bytes": data}` or what `ctx.stash.write(path, data)`
returns); rendered pages arrive in `PAGES`, for `index` and `audit` hooks.

## Drawing nodes

A plugin that makes a `custom` node says how it looks
(see [Draw a node](index.md#draw-a-node)):

```python
plugin.defines(nodes=["custom:keys"])

@plugin.draw("keys", markups=["html"])
def keys(params, ctx):
    return ["<kbd>", *params["node"].get("children", []), "</kbd>"]
```

`params` also has the `format` (`name` and `markup`) and the document's
`source` path. Return `None` to leave the node to the renderer, or
`{"nodes", "files", "diagnostics", "dependencies"}` to add the files that
the nodes name and those the handler read. `html.escape` escapes text.

A hook that is for some formats only says so with `formats=["html"]`, and
one whose result depends on the format has `FORMAT` in its `reads`;
`ctx.format` then has it.

## Concurrency and settings

Handlers may be `async def`; coroutines share one event loop. Handlers run
one at a time unless `Plugin("x", "1.0", max_concurrency=8)` lets more
overlap. The context has `ctx.project` (directory and source files) and
`ctx.site` (title and base URL, which ends in the build's output prefix,
such as a version's folder, when there is one), and sends logs, progress and
diagnostics.

A plugin's settings are files it reads from the site's `.config/`
directory: name them with `config_files`, `{name}` standing for the
plugin's name in `lsdocs.toml`. They are read when the session starts;
`ctx.settings` maps each to its text (None if missing), for the plugin to
parse, and `ctx.config` has `dir` and `name`:

```python
import tomllib

SETTINGS = "acme/{name}/settings.toml"
plugin = Plugin("shout", "0.1.0", config_files=[SETTINGS])

@plugin.hook("shout", scope=Scope.DOCUMENT, stage=Stage.LAYOUT,
             reads=[Node.TEXT], writes=[Node.TEXT])
def shout(params, ctx):
    text = ctx.settings[SETTINGS.format(name=ctx.config["name"])]
    settings = tomllib.loads(text) if text else {}
    ...
```

## Testing

`lsdocs_plugin.testing` calls handlers in-process, as lsdocs would
(`testing.hook_document`, `testing.hook_project`, `testing.parse`,
`testing.render`, `testing.draw`; `collections=` and `stash=` deliver entries and set the
stash), and `testing.run(plugin, documents)` runs every hook, delivering
collections between them:

```python
a = {"source": "a.md", "children": [text("x"), text("y")]}
b = {"source": "b.md", "children": [text("x"), text("y"), text("z")]}
run = testing.run(p, [a, b])
assert run.diagnostics[-1]["message"] == "5"
assert run.entries("counts")[1] == {"from": "t", "source": "b.md", "value": {"n": 3}}
```
