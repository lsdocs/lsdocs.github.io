---
title: Output formats
nav_order: 6
---

# Output formats

lsdocs makes a website unless you name another format:

```sh
lsdocs build                       # html
lsdocs build --format latex        # a book, and no website
lsdocs build --format html,latex   # both, at the same time
```

A format comes from a plugin that renders it: the first one in
`lsdocs.toml` that does. Two built-in plugins are renderers: `render-html`
renders `html`, and `render-latex` renders `latex`, a
[book for XeLaTeX or LuaLaTeX](latex.md). `pdf` stands below for the format
of a plugin you add. A name that no configured plugin renders is an error,
which lists those there are, and nothing is built.

`lsdocs build version` takes `--format` too. `lsdocs serve` and `lsdocs
lint` are about the website.

## Several at once

The plugins are started once and every source file is parsed once. What is
the same for all the formats is done once. One format that fails does not
stop the others: each has a line that says what was made, and the command
exits with 1 if one of them failed. With `-W`, a warning about any of them
counts.

```text
html: 42 document(s), 97 file(s) in site
pdf: 42 document(s), 1 file(s) in site
```

So `lsdocs build -W --format html,pdf` in CI checks that the docs are
right in both.

## Where the files go

The files go to `output_dir`, `site` by default, so a website can offer its
PDF. A format can have a directory of its own beside it, named after the
format (`site-latex`): its plugin decides that, for files that are not to be
published by accident.

A build deletes the files that the last build of the same format wrote and
this one did not. It leaves those of other formats, and your own, alone.

In [versioned docs](versions.md), every format's files go into the folder of
the version. The list of versions and the aliases are about the website only.

## Content for one format

The directive `only` of
[sphinx-addons](../plugins/index.md#sphinx-addons) keeps its content for
some formats:

::::{tab-set}
:::{tab-item} Markdown
````markdown
```{only} html
Press {kbd}`/` to search this site.
```

```{only} not html
See the index at the end.
```
````
:::
:::{tab-item} reStructuredText
```rst
.. only:: html

   Press :kbd:`/` to search this site.

.. only:: not html

   See the index at the end.
```
:::
::::

What it leaves out of a format is in none of that format's pages, menus,
references or search results. Its expression tests tags:

| Tags | True |
|---|---|
| `html`, `format_html`, `builder_html` | In a website. |
| `<name>`, `format_<name>`, `builder_<name>` | In the format of that name, such as `pdf`, and in those written in the markup of that name, such as `typst`. |
| `print` | In a format written in LaTeX or Typst: one for paper. |
| The setting `tags` | Always. |

:::{note}
In Sphinx a PDF is made from LaTeX, so `only:: latex` is for the PDF. It is
not here: write `only:: print`, which is true for both.
:::
