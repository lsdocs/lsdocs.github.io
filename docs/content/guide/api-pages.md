---
nav_order: 5
---

# Generating API pages

The [apidoc plugins](../plugins/index.md#api-documentation) place an item
of your source wherever a page has a directive for it. For a large API,
they can also generate the pages: one for each module, and if you like one
for each class or function. The pages are made anew in every build and
never written to your source directory, so they follow the source.

A generated page is a page like any other. It is made from a template, in
Markdown or reStructuredText, that places items with the same directives
you would write, and you can replace the templates or any single page.

## Turn it on

Give the plugin's settings a `[pages]` table with a `root`, the directory
of the pages in the source directory:

```toml
# .config/lsdocs/python/settings.toml
paths = ["src/shapes"]

[pages]
root = "api"
```

A package `shapes` with a module `shapes.util` then has these pages:

| Page | Holds |
|---|---|
| `api/index` | Links to the top-level modules. |
| `api/shapes/index` | The module `shapes`: a summary of its members, then each in full. |
| `api/shapes/util/index` | The module `shapes.util`, likewise. |

They are in the navigation without more settings. If yours follows a
toctree (see [sphinx-addons](../plugins/index.md#sphinx-addons)), name
`api/index` in it, and the pages below come along.

| Setting in `[pages]` | Default | Meaning |
|---|---|---|
| `root` | none | The directory of the pages, in the source directory. Without it no page is generated. |
| `title` | `"API"` | The title of the page at the root, as plain text. |
| `split` | `"module"` | What has a page of its own: each `module`; `class`, the types directly in a module too; or `item`, everything directly in a module. |
| `markup` | `"md"` | The markup of the built-in templates, `md` or `rst`. The project needs a parser for it that reads directives: `parser-myst` or `parser-rst`. |
| `templates` | none | A directory of [your own templates](#templates), relative to the project directory. |
| `exclude` | none | Patterns of qualified names, as in [`groups`](../plugins/index.md#api-documentation), of items that get no page. |
| `context` | none | A table of your own values for templates. |

`exclude` is about pages only. A class that fits is still shown on the
page of its module. A module that fits has no page, nor has anything in
it. A pattern no item matches is a warning.

```toml
[pages]
root = "api"
split = "class"
exclude = ["shapes.internal", "shapes.*Error"]
```

The plugin's other settings count here too: `private` adds private items,
and the `dialect-preset` of
[`auto_directive_defaults`](../plugins/index.md#api-documentation) holds
for these pages. Whether they show members and summaries is up to the
templates: the built-in ones always show members, and a summary for each
module. To change that, use [a template of your own](#templates).

If you use several apidoc plugins, give each a `root` of its own, such as
`api/python` and `api/rust`, and a `title` that tells them apart in the
navigation:

```toml
[pages]
root = "api/python"
title = "Python API"
```

## Where a page is

A module or namespace is a directory with an `index` page, so its address
stays the same when it gains submodules. With `split`, its other items are
beside that page:

| Item | Page |
|---|---|
| Python module `shapes.util` | `api/shapes/util/index` |
| Python class `shapes.Circle`, with `split` `class` or `item` | `api/shapes/Circle` |
| TypeScript module `io/read` | `api/io/read/index` |
| Lua module `shapes.util` | `api/shapes/util/index` |
| Lua class `Circle` of it, with `split` `class` or `item` | `api/shapes/util/Circle` |
| Rust module `shapes::util` | `api/shapes/util/index` |
| C++ class `shapes::Circle`, with `split` `class` or `item` | `api/cpp/shapes/Circle` |
| C header `shapes.h` | `api/c/shapes.h/index` |
| Objective-C class `Shape` of `Shape.h`, with `split` `class` or `item` | `api/obj-c/Shape.h/Shape` |

- apidoc-clang has a directory for each of its languages, `c`, `cpp` and
  `obj-c`. An Objective-C++ header has a page in `cpp`, in `obj-c` or in both,
  by what is in it.
- C and Objective-C have no modules, and C++ code may be in no namespace.
  Such items are on the page of their header. If `split` gives them a page of
  their own, it is beside that one: `api/c/shapes.h/area`.
- An item with several names has one page, at the name it is documented
  under (see "Re-exports" in
  [API documentation](../plugins/index.md#api-documentation)).
- If two names in a directory are the same, or differ only by case, which is
  one file on Windows and macOS, the second gets its kind added: `Circle` and
  `circle-function`.

## Write a page yourself

A page you write takes the place of the generated one at its path. To
introduce `shapes.Circle` in your own words, with `split = "class"`, write
`docs/api/shapes/Circle.md`:

````md
# Circles

Circles are the only shape without corners.

```{py:auto-class} shapes.Circle
```
````

The generated pages link to it, and so does the navigation. It may be a
`.md` or an `.rst` file, whatever the `markup`.

If your navigation follows a toctree, the page you write for a module, or
for the root, needs a toctree of the pages below it. Only generated pages
list those by themselves.

You can also place an item by name on a page elsewhere, in a tutorial say.
Then both pages show it, and links to it go to the one you wrote. If your
page shows it only through an `auto-group`, they go to the generated one.

## Templates

A template is a [Jinja](https://jinja.palletsprojects.com/en/stable/templates/)
file that gives the whole text of a page, front matter included. It is read
by [MiniJinja](https://docs.rs/minijinja/latest/minijinja/syntax/), which
has Jinja's filters but not Python's methods: write
`{{ item.name | upper }}`, not `{{ item.name.upper() }}`. To use your own
templates, set `templates` to their directory:

```toml
[pages]
root = "api"
split = "class"
templates = "templates"
```

A file is named for what the pages are about and the markup it is written
in. This one is for the pages of classes, `templates/class.md.jinja`:

```jinja
---
title: {{ item.name | tojson }}
---
# The class {{ item.name }}

{{ auto(item, summary=true) }}

[Report a problem](https://example.com/issues/new?title={{ item.qualified_name }})
```

For the page of a Python constant (with `split = "item"`), the plugin
looks for these, and takes the first there is:

1. `py/constant.md.jinja`: the domain and the construct.
2. `constant.md.jinja`: the construct in any domain.
3. `variable.md.jinja`: the generic construct of its kind.
4. `item.md.jinja`: any item but a header. Modules too, if there is no
   `module` template.
5. The built-in template.

Each is looked for with `.rst.jinja` too, second unless `markup` is `rst`.
The constructs are those of the `auto-` directives, listed with
[each plugin](../plugins/index.md#api-documentation). Three names are for
the other pages:

- `index`: the page at the root. In apidoc-clang, that of each language
  too, or `c/index`, `cpp/index` and `obj-c/index`.
- `module`: a module or namespace of any language.
- `header`: a C, C++ or Objective-C header.

The built-in templates are `index`, `module`, `header` and `item`, in both
markups. Include one to add to it, as in `templates/module.md.jinja`:

```jinja
{% include "builtin/module.md.jinja" %}

Part of {{ project.name }} {{ project.version }}.
```

Templates may include, import and extend others of yours in the same way,
by their path in the directory. A mistake in a template, an unknown name
included, stops the build with the file and line. Test a value of
`context` that may be missing with `is defined`.

### What a template sees

| Name | Value |
|---|---|
| `item` | The item the page is about; none on an `index` page. |
| `members` | The items directly in it, in source order. On an `index` page, the top-level ones. |
| `pages` | The pages directly below this one. |
| `title` | The title other pages link to this one by. |
| `domain` | The language's domain, `"py"`; none on the root page of apidoc-clang. |
| `split` | The setting. |
| `project` | The `name` and `version` from [`lsdocs.toml`](configuration.md#project), none if not set. |
| `context` | The table `[pages.context]` of the settings. |

An item has:

| Name | Value |
|---|---|
| `name`, `qualified_name` | `Circle` and `shapes.Circle`. |
| `construct` | What it is: `class`, `function`, `class-method`. |
| `directive` | The directive that places it, `py:auto-class`. None if there is none, as for something from another package. |
| `is_module` | Whether it is a module or namespace. |
| `private` | Whether it is private (see the setting `private`). |
| `groups` | The names of its groups. |
| `members` | The items directly in it. |
| `page` | The page about it, generated or written in its place; for a re-export, the page that shows the item. None if there is none. |

A page has `title`, `path` (its source path), `is_module` and `item`. Doc
comments and signatures are not among these: the directives show them.

Four functions write what differs between Markdown and reStructuredText:

- `auto(item)` is the directive that places the item. Its options are
  `members` and `summary`, `true` or `false`, and `preset`, a dialect
  preset; one you leave out has its
  [default](../plugins/index.md#api-documentation). It is an error for an
  item without a directive.
- `link(page)` is a link to a page.
- `code(text)` is the text as inline code, even if it has backticks.
- `text(text)` is the text as it is: `__init__` is not made bold, say.

In reStructuredText, the filter `underline` makes a title:
`{{ code(item.name) | underline("=") }}`.

### An example

This `templates/module.md.jinja`, for `split = "class"`, links to the
classes of a module by the groups they are in, then to what is in no group,
submodules included, and shows the members without a page last (not a
submodule that `exclude` leaves out). A heading is left out if nothing
would be below it:

```jinja
---
title: {{ item.name | tojson }}
---
# {{ item.name }}

{{ auto(item, members=false) }}

{% for group in context.groups %}
{% for member in members if member.page and group in member.groups -%}
{% if loop.first %}## {{ group }}

{% endif -%}
- {{ link(member.page) }}
{% endfor %}
{% endfor %}

{% for member in members if member.page and not member.groups -%}
{% if loop.first %}## More

{% endif -%}
- {{ link(member.page) }}
{% endfor %}

{% for member in members
   if member.directive and not member.page and not member.is_module %}
{% if loop.first %}## Members{% endif %}

{{ auto(member) }}
{% endfor %}
```

The groups to list, and their order, are in the settings:

```toml
[pages]
root = "api"
split = "class"
templates = "templates"

[pages.context]
groups = ["Round", "Angular"]

[groups]
Round = ["shapes.Circle", "shapes.Oval"]
Angular = ["shapes.Square"]
```

## While you edit

`lsdocs serve` makes the pages again when the source, a template or a
setting changes, and adds and removes pages as modules and classes come
and go.
