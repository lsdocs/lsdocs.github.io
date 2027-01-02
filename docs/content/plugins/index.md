---
title: Built-in plugins
nav_order: 2
---

# Built-in plugins

These plugins ship with lsdocs and run inside it. Add one with
`builtin = "<name>"`. `lsdocs init` starts a project with parser-myst,
parser-rst, sphinx-addons, extras, transform-toc, transform-links,
transform-nav, transform-highlight and render-html; add the others as
you need them. Each also ships on its own as an executable (see
[Executables](#executables)).

Each reads its settings from `.config/lsdocs/<name>/settings.toml` next
to `lsdocs.toml`, `<name>` being its `name` there (so two instances keep
separate settings): the tables below list the keys. A missing file means
the defaults; an unknown key is an error. parser-rst reads docutils' own
`docutils.conf` instead. See [Configuration](../guide/configuration.md#plugin-settings).

Plugins share data through **collections**: named lists of entries any
plugin may write and any may read (see [the protocol](../reference/protocol.md#collections)).
The ones these plugins write and read are listed under each; `lsdocs
shapes` lists them for a project, with the shape of their entries.

## Executables

Each plugin is also an executable, `lsdocs-<builtin>`, for using another
version than the one built into lsdocs with
`command = ["lsdocs-<builtin>", "run-plugin"]` (see
[Configuration](../guide/configuration.md#executables-in-place-of-built-ins)).
`--version` prints the plugin's version and protocol version; plugin
commands run as `lsdocs-<builtin> <command> [args...]`. Install it with
`cargo binstall <crate>`, `pip install <package>` (or run it with `uvx`)
or `npm install -g <npm package>` (or `npx`):

| Executable | Crate | PyPI | npm |
|---|---|---|---|
| `lsdocs-parser-myst`, `lsdocs-parser-pulldown-cmark` | `lsdocs-parser-markdown` | `lsdocs-parser-markdown` | `@lsdocs/parser-markdown` |
| `lsdocs-parser-rst` | `lsdocs-parser-rst` | `lsdocs-parser-rst` | `@lsdocs/parser-rst` |
| `lsdocs-sphinx-addons` | `lsdocs-sphinx-addons` | `lsdocs-sphinx-addons` | `@lsdocs/sphinx-addons` |
| `lsdocs-extras` | `lsdocs-extras-plugin` | `lsdocs-extras` | `@lsdocs/extras` |
| `lsdocs-apidoc-python` | `lsdocs-apidoc-python` | `lsdocs-apidoc-python` | `@lsdocs/apidoc-python` |
| `lsdocs-apidoc-typescript` | `lsdocs-apidoc-typescript` | `lsdocs-apidoc-typescript` | `@lsdocs/apidoc-typescript` |
| `lsdocs-apidoc-rust` | `lsdocs-apidoc-rust` | `lsdocs-apidoc-rust` | `@lsdocs/apidoc-rust` |
| `lsdocs-apidoc-clang` | `lsdocs-apidoc-clang` | `lsdocs-apidoc-clang` | `@lsdocs/apidoc-clang` |
| `lsdocs-apidoc-lua` | `lsdocs-apidoc-lua` | `lsdocs-apidoc-lua` | `@lsdocs/apidoc-lua` |
| `lsdocs-ext-ref` | `lsdocs-ext-ref` | `lsdocs-ext-ref` | `@lsdocs/ext-ref` |
| `lsdocs-ext-links` | `lsdocs-ext-links` | `lsdocs-ext-links` | `@lsdocs/ext-links` |
| `lsdocs-transform-highlight` | `lsdocs-transform-highlight` | `lsdocs-transform-highlight` | `@lsdocs/transform-highlight` |
| `lsdocs-transform-links` | `lsdocs-transform-links` | `lsdocs-transform-links` | `@lsdocs/transform-links` |
| `lsdocs-transform-nav` | `lsdocs-transform-nav` | `lsdocs-transform-nav` | `@lsdocs/transform-nav` |
| `lsdocs-transform-toc` | `lsdocs-transform-toc` | `lsdocs-transform-toc` | `@lsdocs/transform-toc` |
| `lsdocs-render-html` | `lsdocs-render-html` | `lsdocs-render-html` | `@lsdocs/render-html` |
| `lsdocs-render-latex` | `lsdocs-render-latex` | `lsdocs-render-latex` | `@lsdocs/render-latex` |
| `lsdocs-versions` | `lsdocs-versions` | `lsdocs-versions` | `@lsdocs/versions` |

Where one package holds two executables, running one without installing
names the package: `uvx --from lsdocs-parser-markdown lsdocs-parser-myst`,
`npx -p @lsdocs/parser-markdown lsdocs-parser-myst`. The apidoc
executables need what their plugins need at run time (libclang; cargo
and a nightly toolchain for apidoc-rust), as described below.

## parser-myst

Parses `.md` and `.markdown` files as MyST: CommonMark with tables, task
lists, footnotes, definition lists, math, alerts and heading ids, plus
YAML or TOML front matter (see [Writing pages](../guide/writing.md)), and
MyST's syntax extensions: directives in ```` ```{name} ```` and
`:::{name}` fences, `` {name}`text` `` roles and `(label)=` targets. The
directives of [admonitions](../guide/writing.md#admonitions) are built in.
Built on markdown-it.

In API doc comments it also reads the markup of Doxygen or of JSDoc, as
the comment's style says: see
[Doxygen and JSDoc comments](#doxygen-and-jsdoc-comments).

## parser-pulldown-cmark

Parses `.md` and `.markdown` files as the pulldown-cmark library reads
them: the same constructs as parser-myst, without directives, roles or
targets. List one Markdown parser per project.

| Setting | Default | Meaning |
|---|---|---|
| `smart-punctuation` | `false` | Curly quotes, en and em dashes, and ellipses. |

## parser-rst

Parses `.rst` files with a port of docutils' parser and transforms (see
[reStructuredText](../guide/restructuredtext.rst)).

Its settings are docutils' own, in `.config/lsdocs/<name>/docutils.conf`
(docutils' INI format), so an existing `docutils.conf` works as it is:
the `[general]`, `[parsers]` and `[restructuredtext parser]` sections'
settings it implements (`tab_width`, `raw_enabled`, `pep_references`,
`rfc_references`, `id_prefix`, ...), and `file_insertion_enabled` (on by
default: let `include`, `raw :file:` and `csv-table :file:` read files;
a page is parsed again when a file it read changes). Other sections are
skipped; docutils settings it does not implement are a warning.

```ini
[restructuredtext parser]
pep_references: yes
file_insertion_enabled: no
```

## sphinx-addons

The directives and roles Sphinx adds to docutils, in reStructuredText and
in Markdown alike (as [MyST](../guide/writing.md#directives-and-roles)
writes them). Its hooks run before the others that read what it makes.

- **Code:** `code-block` (`:caption:`, `:name:`, `:linenos:`,
  `:emphasize-lines:`, `:dedent:`), `literalinclude` (`:lines:`,
  `:start-after:`, `:end-before:` and the rest; the language defaults to
  the file's extension) and `highlight`.
- **Notes:** `versionadded`, `versionchanged`, `deprecated`,
  `versionremoved`, `seealso`, and `todo` / `todolist`. All but `todolist`
  take `:collapsible:` (see [Admonitions](../guide/writing.md#admonitions)).
- **Content:** `only`, `centered`, `hlist`, `glossary`, `sectionauthor`,
  `codeauthor`, `acks`, `rubric` (with `:heading-level:`),
  `tabularcolumns` (ignored) and `math` with `:label:`.
- **Index:** the `index` directive and role add entries (`single`,
  `pair`, `triple`, `see`, `seealso`) to a generated `genindex` page,
  which `` :ref:`genindex` `` links to.
- **Structure:** `toctree`, as a list of links to the pages it names and
  their sections. The pages a page's toctrees name become its children in
  the navigation (`nav_children`, for transform-nav), in a group titled by
  the toctree's `:caption:` if it has one, and `:numbered:` numbers their
  sections (`1.2. Title`).
- **Roles:** `ref`, `doc` (to a page in any format), `numref`, `term`,
  `eq`, `any`, `download`, and the inline roles `abbr`, `command`, `dfn`,
  `file`, `guilabel`, `kbd`, `mailheader`, `makevar`, `manpage`,
  `menuselection`, `mimetype`, `newsgroup`, `program`, `regexp`, `samp`
  and `index`.

| Setting | Default | Meaning |
|---|---|---|
| `file_access` | `true` | Let `literalinclude` read files. A page is transformed again when a file it read changes. |
| `tags` | `[]` | Tags `only` expressions test, besides those of the [format](../guide/formats.md#content-for-one-format). |
| `todo_include_todos` | `false` | Show todos. |
| `numfig` | `false` | Number figures, tables and code blocks with a caption, for `numref`. |
| `numfig_format` | Sphinx's | `{ figure = "Fig. %s", table = "Table %s", code-block = "Listing %s" }` |
| `math_number_all` | `false` | Number every `math` directive. |
| `highlight_language` | none | The language of code blocks that name none. |
| `show_authors` | `false` | Show `sectionauthor` and `codeauthor`. |
| `manpages_url` | none | Where `manpage` links: `"https://man.example/{page}.{section}"`. |
| `toctree_nav` | `true` | Make toctrees the navigation (through `nav_children`). |

Its cross-reference roles become `pending_reference`s, and it writes a
`link-targets` entry for each label, term, equation, option, environment
variable, configuration value, grammar token and page (`std:doc`, named
by its path without the extension), which
[transform-links](#transform-links) matches them against.

It brings the `rst` domain too: the directives `rst:directive`,
`rst:directive:option` and `rst:role` document reStructuredText's own
constructs, and the roles `rst:dir` (directives and their options) and
`rst:role` link to them; it writes these roles to `link-roles`.

The domains of programming languages (`py`, `ts`, `rs`, `c`, `cpp`, `obj-c`) are
the [apidoc plugins'](#api-documentation). Link shortcuts (Sphinx's
`extlinks`) are [ext-links](#ext-links)'.

## extras

Content features lsdocs adds of its own, neither docutils' nor Sphinx's,
in reStructuredText and in Markdown alike. Its settings are for
[admonitions](#admonitions).

- **Content tabs:** a `tab-set` directive of `tab-item`s, each with its
  label as the argument (sphinx-design's names; its `sync-group`,
  `selected`, `sync`, `name` and class options are accepted and ignored).
  Themes show them as tabs; see [Writing pages](../guide/writing.md).
- **Buttons:** `button-link` (to a URL or a page's path) and `button-ref`
  (to a page by name, with or without its extension, or a label; its
  `ref-type`, `any` by default, can say `doc` or `ref`), with their text
  as content (sphinx-design's names). `color`, `outline`, `align`,
  `expand` and `tooltip` are used; `click-parent`, `shadow` and the class
  options are accepted and ignored. Themes draw them as buttons.
- **Icons:** the role `ii`; see [Writing pages](../guide/writing.md#icons).
- **Admonitions** of a site's own.

### Icons

| Names start with | Pack | License |
|---|---|---|
| `material/` | [Material Design Icons](https://pictogrammers.com/library/mdi/) | Apache-2.0 |
| `octicons/` | [Octicons](https://primer.style/octicons/); the name ends in the size it is drawn for, `git-branch-16` | MIT |
| `fontawesome/solid/`, `fontawesome/regular/`, `fontawesome/brands/` | [Font Awesome Free](https://fontawesome.com/search?ic=free) | CC-BY-4.0 |
| `simple/` | [Simple Icons](https://simpleicons.org/), the marks of brands | CC0-1.0 |

The packs are part of lsdocs: nothing is downloaded, and a page asks no other
site for an icon. The icons that pages use are written once, to
`_assets/icons.<hash>.css`.

- That file names the packs it has icons of, with their licenses, which is the
  credit that Font Awesome's license asks for.
- Some of Simple Icons' brands have a license of their own, a few of them for
  non-commercial use only; the file names it beside the icon. A brand's owner
  may have rules for its mark too. Whether your site may show one is yours to
  check.

### Admonitions

```toml
# .config/lsdocs/extras/settings.toml
[admonitions.reading-list]
icon = "material/library"
color = "#2b9b46"

[admonitions.note]
override = true
title = "Aside"
icon = "images/pencil.svg"
```

Each table of `admonitions` is a kind, named in lower-case letters, digits,
`-` and `_`:

| Key | Default | Meaning |
|---|---|---|
| `title` | the kind's own, or made from a new kind's name ("Reading list") | The title of an admonition that is given none. |
| `icon` | the theme's | An icon, named as the role `ii` names it. |
| `color` | the theme's | A hex color, `rgb(...)` or the name of a CSS color. |
| `override` | `false` | The kind exists already: change how it looks. |

Without `override` the kind is new, and gets a directive of its name. Its
argument is a title, and its options are `collapsible` and `name` (`class` is
accepted and ignored):

```md
:::{reading-list} For the winter
:collapsible: open

- *The Mythical Man-Month*
:::
```

A name that is taken (`note`, `seealso`, another plugin's directive) is an
error, so that no kind is changed by accident. With `override = true`,
every admonition of the kind gets the title, icon and color, however it was
written: as a directive, as an alert (`> [!NOTE]`) or in a doc comment. The
directive itself stays as it was. The titles of `versionadded` and its like
hold the version, so `title` does not change them. lsdocs does not check that
the kind exists, so if nothing changes, look for a typo in the name.

## API documentation

The apidoc plugins (apidoc-python, apidoc-typescript, apidoc-rust,
apidoc-clang and apidoc-lua) document an API from its source, and each brings its
language's **domain**: the directives and roles to place an item of the
source in a page, document one by hand, and link to one, in
reStructuredText and Markdown alike. A plugin hosts one language, or
several that live together in source: apidoc-clang hosts C, C++ and
Objective-C, with the `c`, `cpp` and `obj-c` domains.

You write the pages and say where each item goes, or have the plugins
[generate the pages](../guide/api-pages.md). A page of Python API, in
Markdown:

````md
# Shapes

Every shape has an area.

```{py:auto-class} shapes.Circle
```

```{py:auto-function} shapes.distance
```
````

An item is placed with its signature, its doc comment and its members. A
doc comment is split into sections (parameters, returns, raises, ...) by
its style (`doc_style`), and its text is parsed by the project's parser
for its markup (`doc_format`), whatever the markup of the page: a
reStructuredText docstring reads as such in a Markdown page, if a
reStructuredText parser is configured. It is then part of the page, as if
written there: its tab sets are tab sets, its `index` entries are in the
index. Its headings are sections of the page, nested below the heading the
item is placed under and listed in the page's table of contents, and
directives work in it, the domain's own included (another apidoc plugin's
only if that plugin is configured later).

**Types in signatures.** A type that a signature names is a link to where
it is documented, by whatever name the source file imports it: in this
project, or in another one whose inventory [ext-ref](#ext-ref) reads
(Python's has `int` and `pathlib.Path`). A type documented nowhere is
text, without a warning.

**On the page.** What is said about an item, its members included, is
indented below its signature. The page's table of contents lists the items
by name, nested as they are on the page; one shown more than once is listed
only where links to it lead. In the `default` theme, only the part of the
list around what is being read is open, if the browser runs scripts.

**Directives.** Each of a domain's constructs (a class, a function, a
namespace, ...) has two directives:

- `<domain>:<construct>` documents one by hand, its signature as the
  argument (`py:class-method`, `cpp:enum-class`). Its content may hold
  the constructs inside it: a `py:class` its methods, a `cpp:namespace`
  its members.
- `<domain>:auto-<construct>` places the item of the source its argument
  names (`py:auto-class`), with its members unless it has the
  `:no-members:` option. A module's members are not its submodules: place
  each one. An item of another construct
  is a warning, and nothing is placed; a kind's generic construct takes the finer ones of its
  kind (`py:auto-method` takes a class method, `py:auto-class-method`
  only those).

```rst
.. py:current-module:: shapes

.. py:class:: Circle(radius)

   A circle.

   .. py:method:: area()

      Its area.

.. py:auto-function:: shapes.distance
```

A scope construct (a module, a namespace) with content is the scope of
that content only; without content, it is the current scope until the
next one or the end of the page. One inside another's content is named
inside it (`cpp:namespace:: inner` in `outer`'s is `outer::inner`). A
domain's scope directive (`py:current-module`, `cpp:current-namespace`)
sets the current scope without documenting anything. A domain has only
the directives and roles its plugin lists below: a name it does not
declare is an unknown directive.

**Options.** Every `auto-` directive takes these:

| Option | Meaning |
|---|---|
| `:no-members:` | Leave out the members, where the default is to show them. |
| `:with-summary:` | Put a summary before the members. |
| `:dialect-preset:` | How the doc comments it shows are written: `plain`, `google`, `numpy`, `sphinx`, `doxygen` or `jsdoc`. |
| `:no-text:` | Of an `auto-group`: leave out the title and the text of the group. |
| `:with-members:`, `:no-summary:`, `:with-text:` | The opposites, for where a setting changes the default. |

A summary is a table for each kind of member, submodules included: the
name, linked to where the member is documented, and the first paragraph of
its doc comment. For an `auto-group`, it is of the group's items. Without
the members, it makes an index page:

````md
```{py:auto-module} shapes
:no-members:
:with-summary:
```
````

A dialect preset sets the style and the markup of doc comments in one go,
whatever the settings say. `sphinx` is written in reStructuredText,
`doxygen` and `jsdoc` in Markdown, and the others in the markup set
(`doc_format`). It holds for the members too. Which group an item is in, and
what `\copydoc` copies, go by the settings alone.

The setting `auto_directive_defaults` changes the defaults of `no-members`,
`with-summary`, `no-text` and `dialect-preset` for all of a plugin's domains, or for
one, whose own come first:

```toml
# .config/lsdocs/clang/settings.toml
paths = ["include"]

[auto_directive_defaults]
with-summary = true

[auto_directive_defaults.c]
dialect-preset = "plain"
```

A preset comes from the first of these that has one: the directive, the
`doc_style` of the source's own entry (see the settings below), the
defaults here, the plugin's `doc_style`, the language's default. Unlike a
directive's preset, one set here counts for groups and `\copydoc` too.

**Roles.** `` :py:func:`name` `` (in Markdown, `` {py:func}`name` ``)
links to an item a page places or documents by hand; `~name` shows only
its last part, `` :py:func:`text <name>` `` shows `text`. Each role
takes some object types (`py:attr` takes attributes and properties), and
`obj` takes any. A name is looked up in the scope the reference is
written in, then as the end of a qualified name. An untitled reference
to a function, method or constructor shows `()` after its name
(`area()`) if its role takes one of those, so `obj` and `macro` links
never do. A reference the domain lacks tries its fallback domains, in
the same plugin (`cpp` falls back to `c`, then `obj-c`), in pages and doc comments
alike; one still not found is left to
[transform-links](#transform-links): another project's object, through
[ext-ref](#ext-ref), say.

**Aliases.** Sphinx's names are aliases where they behave exactly like
the names they stand for (`py:automodule` for `py:auto-module`,
`py:meth` for `py:func`); editors list them, with the name they stand
for.

**Targets.** Item anchors are `<domain>.<qualified name>` (`py.shapes.Circle`),
so `ref` and links by anchor reach them too. Every item a page places or
describes is a `link-targets` entry, and every role a
`link-roles` entry (see [transform-links](#transform-links)), so other
plugins' references and this project's inventory (ext-ref's) find them.

**Re-exports.** In Python and TypeScript, an item has every name it is
exported as, and is documented in full under one of them:

- An item of a public module is documented under the name it has there.
  With `from .shapes import Square` in `geo/__init__.py`, that is
  `geo.shapes.Square`, and `geo.Square` is another name of it.
- An item of a private module has the name it is exported as. With
  `from ._impl import Circle` there, that is `geo.Circle`. If several
  modules export it, it is in the one with the shortest path.

Directives, roles, patterns of groups and tags such as `\copydoc` take any
of the names, and links lead to the one place that documents the item. A
module placed on a page lists what it re-exports: as a link if another
place shows the item, else as the item itself. An import from another
package is listed as it is written. The section of each plugin says
what counts as exported. [apidoc-rust](#apidoc-rust) follows rustdoc, and
[apidoc-lua](#apidoc-lua) has rules of its own.

**Overloads.** An overloaded function (or method, or constructor) is one
item: one directive places it, and links lead to it. Each overload is shown
with its own signature and doc comment:

```cpp
/** Moves by a number of steps.
 * \param by  How many. */
void move(int by);

/** Moves by a vector.
 * \param v  Where to. */
void move(Vec v);
void move(Vec v, bool slow);
```

An overload without a comment is listed with the one before it, as
`move(Vec v, bool slow)` is here. If only one has a comment, it is shown
below all the signatures. A summary shows the first comment. An overload
that is private or internal is left out on its own.

**Groups.** A group is a name shared by items that belong together. A page
places a group with one directive, in place of one for each item, and an
item added to the group later is on the page too:

````md
## Helpers

```{py:auto-group} helpers
```
````

An item is put in a group where it is documented, by a tag on an unindented
line of its own in its doc comment:

| `doc_style` | Tag |
|---|---|
| `plain`, `google`, `numpy`, `sphinx` | `:group: Unit helpers` |
| `doxygen`, `jsdoc` | `@group Unit helpers`, or `@ingroup helpers io` for several groups (`\group` and `\ingroup` too) |

`@ingroup` separates names by spaces; the others take the rest of the line
as one name, and are repeated for several groups. Names are case-sensitive.
The tag is not shown. A tag in the comment of any overload counts for the
function. A tag in a code block is code. In C, C++ and Objective-C headers, Doxygen's `@{ ... @}` puts
items in a group too (see [apidoc-clang](#apidoc-clang)).

Items without a tag get their groups from the setting `groups`, which gives
each group patterns of qualified names, as the language writes them
(`shapes.to_px`, `geo::Circle`). `*` stands for any characters within one
part of a name, `**` across parts:

```toml
# .config/lsdocs/python/settings.toml
paths = ["src/shapes"]

[groups]
helpers = ["shapes.to_*", "shapes.from_*"]
"File formats" = ["shapes.io.**"]
```

`<domain>:auto-group` places the items of a group, in source order within a
file (a header's macros first). It adds no heading: write that above it.
Its options hold for each item it places, but
`:with-summary:` is one summary of them all. On a page it places every item of the domain in the group, except
one already shown as a member of another it places. In a doc comment it
places only the members of the item documented there, so a module can lay
out its own:

```python
"""Draw shapes.

Helpers
-------

These convert between units.

.. py:auto-group:: helpers
"""

def to_px(mm):
    """Convert to pixels.

    :group: helpers
    """
```

`py:auto-module:: shapes` then shows `to_px` under "Helpers", and after the
doc comment only the members it does not place, by group or by name. With
`:no-members:`, what the doc comment places is still shown.

Some comments give a group a title and a text: Doxygen's
[`\defgroup`](#apidoc-clang), and [LDoc's `@section`](#ldoc-comments). They are
shown before the items, the title as a line in bold, unless the directive has
`:no-text:`. If several comments of a domain give the group one, it is that of
the first file by path (case-sensitive); in a doc comment, one of the same file
comes before it. The text may place other groups, and a group with a text needs
no items.

An item may be shown in several places. Links to it go to where it is placed
by name, itself or as a member of an item placed by name; if only groups
show it, to the first of those pages by source path (case-sensitive). In
both cases a page you write comes before a
[generated one](../guide/api-pages.md). An empty group and a pattern no item matches are warnings; a tag naming a group
that nothing places is not.

**Images.** The images of a doc comment are shown with it: `![A circle](circle.png)`
in Markdown, `.. image::` and `.. figure::` in reStructuredText, and
[`\image`](#doxygen-and-jsdoc-comments) in Doxygen comments. The setting
`image_root` is the directory of those named by a relative path:

```toml
# .config/lsdocs/python/settings.toml
paths = ["src/shapes"]
image_root = "docs/images"
```

Without it, a relative path is looked up from the page that shows the
comment. An absolute path always works. An image outside of the docs' source
directory is copied to `_images/` in the output. An image in raw HTML is not
looked up.

**Problems in doc comments.** A warning about something a doc comment says,
such as a link to nothing, gives the line and column in the source file:

```text
warning[missing-reference]: C:/geo/include/geo.h:5:4: no target for `c:obj` `nothing`
```

The same warning is reported once, however many pages show the comment. One
that depends on the page, such as for a relative link, is reported for each.
If the place in the file is not known, as with text from `\copydoc`, a broken
link is reported on each page that shows the item, and a missing image without
a place.

Settings every apidoc plugin takes, besides its own:

| Setting | Default | Meaning |
|---|---|---|
| `private` | `false` | Document private items too. |
| `doc_format` | the language's | The markup of doc comments: the extension of a parser (`rst`, `md`). |
| `doc_style` | the language's | How doc comments write their sections: `plain` (none), `google`, `numpy`, `sphinx` (field lists: `:param x:`), `doxygen` (`\param x`) or `jsdoc` (`@param x`), the last two [described below](#doxygen-and-jsdoc-comments). The default is `sphinx` for Python, `jsdoc` for TypeScript and Lua, `doxygen` for C, C++ and Objective-C, and `plain` for Rust. |
| `primary` | `false` | Also take the domain's roles without their prefix (`:func:` for `:py:func:`), as Sphinx's `primary_domain`. In a plugin of several languages, the domain whose roles they are: `primary = "cpp"`. |
| `groups` | none | The groups of items without a group tag: a table from a group's name to patterns of qualified names, as described above. |
| `auto_directive_defaults` | none | Defaults for the options of the `auto-` directives, for all domains or for one, as described above. |
| `image_root` | none | The directory of the images doc comments name by a relative path, itself relative to the project directory or absolute, as described above. |
| `pages` | none | Generate the pages of the API: see [Generating API pages](../guide/api-pages.md). |

An entry of the setting that names the sources (`paths`, or `crates` for
Rust) may set `doc_format` and `doc_style` for the files under its path.
An entry inside another's path with nothing else adds no items, only these
settings:

```toml
# .config/lsdocs/python/settings.toml
paths = [
    "src/shapes",
    { path = "src/shapes/legacy", doc_style = "numpy" },
]
```

### Doxygen and JSDoc comments

The styles `doxygen` and `jsdoc` (which is TSDoc's too) are for comments
written with tags:

```c
/**
 * Opens a file, like \c fopen.
 *
 * \param[in] path  Where it is.
 * \param mode      How to open it.
 *
 * -# It is locked.
 * -# It is read.
 *
 * \retval 0  It is open.
 * \retval 1  It is locked by another program.
 */
int open_file(const char *path, int mode);
```

They differ in what a tag is and in where its text ends:

| | `doxygen` | `jsdoc` |
|---|---|---|
| A tag starts with | `\` or `@` | `@` |
| Its text ends | at a blank line or the next section tag; what follows is the description again | at the next tag |
| An unknown tag | is text | titles a section |

A tag in a code block is code.

**Sections of `doxygen`:**

| Tag | Shown as |
|---|---|
| `\param`, `\tparam` | Parameters and type parameters. `\param[in]`, `[out]` and `[in,out]` show the direction. |
| `\return`, `\returns`, `\result` | The return value. |
| `\retval 0 Text` | A list of return values. |
| `\throw`, `\throws`, `\exception` | Exceptions. |
| `\brief`, `\short`, `\details` | The description, in place. |
| `\note`, `\warning`, `\attention`, `\remark`, `\remarks`, `\pre`, `\post`, `\invariant`, `\todo`, `\bug`, `\test`, `\author`, `\authors`, `\version`, `\date`, `\copyright` | A section of that title (`\pre` is "Precondition", `\post` "Postcondition"). |
| `\par Title` | A section of that title, with the paragraph or code block after it. |
| `\since`, `\deprecated`, `\see`, `\sa` | The version, a deprecation notice, "See also". |

**Sections of `jsdoc`:**

| Tag | Shown as |
|---|---|
| `@param`, `@arg`, `@argument` | Parameters: `@param {string} [name=me] - Who.` is optional, with the default `me`. |
| `@typeParam`, `@template` | Type parameters. |
| `@property`, `@prop` | Attributes. |
| `@returns`, `@return`, `@yields`, `@yield` | The return value, or what a generator yields. |
| `@throws`, `@exception` | Exceptions. |
| `@description`, `@desc`, `@summary`, `@classdesc`, `@file`, `@fileoverview` | The description, in place. |
| `@example` | An example. With a fenced code block in it, it is Markdown, and text on the tag's line its title; without one, all of it is code. `<caption>` gives either a title. |
| `@defaultValue`, `@default` | "Default:" and the value. |
| `@remarks`, `@todo`, `@author`, `@version`, `@license`, `@copyright` | A section of that title. |
| `@since`, `@deprecated`, `@see` | The version, a deprecation notice, "See also". |
| `@privateRemarks` | Nothing. |
| `@public`, `@beta`, `@readonly`, `@class`, `@module` and others that say what the item is | Nothing. |

In an example, a line that starts with a decorator (`@Injectable()`) is
code, going by its capital letter.

**In both styles,** "See also" takes a list of names and URLs, separated by
commas, or a sentence: names and URLs become links. An exception's tag may
leave out the type (`@throws If it fails.`), and sections of one title are
shown as one.

**Documentation of another item.** A comment can show what another says:

| `doc_style` | Tag | Puts in |
|---|---|---|
| `doxygen` | `\copydoc name` | The other item's documentation. |
| `doxygen` | `\copybrief name`, `\copydetails name` | Its first paragraph, or the rest. |
| `jsdoc` | `{@inheritDoc name}` | Its text, `@remarks`, parameters and return value. |
| `jsdoc` | `{@inheritDoc}`, or a line `@inheritDoc` | The same, of what the item extends, implements or overrides. |

```c
/** Reads a number of bytes.
 * \param n  How many. */
int get(int n);

/** \copydoc get
 * \note It waits. */
int get_all(int n);
```

What a JSDoc comment says itself of a parameter or the return value stands.
References in the text lead where they do in the other comment. The other
item's groups are not taken over, and it may be a private one. A name that
is not found, or that several items have, is a warning.

The name of an overloaded function stands for its first documented overload.
In C++, `\copydoc move(Vec, bool)` names one overload by the types of its
parameters. If none has them, the first documented one is copied, with a
warning.

**Markup.** With Markdown comments (`doc_format = "md"`),
[parser-myst](#parser-myst) reads the style's markup besides its own.
Another parser shows it as text; the sections above don't depend on the
parser.

For `doxygen`, a command starting with `\` or `@`:

| Written | Shown as |
|---|---|
| `\c word`, `\p word` | Inline code. |
| `\b word` | Strong. |
| `\e word`, `\em word`, `\a word` | Emphasis. |
| `\f$ ... \f$`, `\f( ... \f)`, `\f[ ... \f]` | Math, the last on lines of its own. |
| `\n` | A line break. |
| `-# text` | A numbered list, nested by indentation. |
| `\li text`, `\arg text` | A bullet list. |
| `\code ... \endcode`, `\code{.py}` | A code block, in the item's language if it names none. |
| `\verbatim ... \endverbatim` | A code block of plain text. |
| `\section name Title`, `\subsection`, `\subsubsection`, `\paragraph` | A heading of level 1 to 4 with the label `name`. Without a title, it is the name. |
| `\anchor name` | A label: of what follows, when alone on its line, or of that place in the text. |
| `\image html file "Caption" width=400px` | On a line of its own, a figure. The caption, `width` and `height` may be left out. |
| `\image{inline} html file` | An image in the sentence. |

An image for another format than `html`, such as `latex`, is left out. A
relative path is looked up in [`image_root`](#api-documentation).

For `jsdoc`, `{@code text}` is inline code, `{@literal text}` text without
markup, and `{@label NAME}` nothing. Other inline tags stay as written,
except the links [apidoc-typescript](#apidoc-typescript) reads.

## apidoc-python

Documents Python packages from their source code, without running or
importing them: each module, class, function, method, property,
attribute and type alias, with its signature and its docstring. Only
[native extension modules](#native-extension-modules) are loaded, by a
Python of yours.
Docstrings are reStructuredText with Sphinx field lists; set
`doc_format = "md"` for Markdown, and `doc_style = "google"` or
`"numpy"` for those styles' sections.
Names starting with `_` and names a module's `__all__` leaves out are
private, and left out unless `private = true`.

A function with `@overload`s has their
[signatures and docstrings](#api-documentation), not the signature of its
implementation. The implementation's docstring, if there is one, comes first,
below all the signatures. A class whose `__init__` has `@overload`s is shown
the same way, with the class's docstring first.

What a module [re-exports](#api-documentation) is documented too:

- With an `__all__`, the imports it lists. It may be extended (`+=`,
  `extend`, `append`), also with the `__all__` of a module it imports
  (`_impl.__all__`).
- Without one, imports written `import x as x` or `from m import x as x`,
  and in an `__init__.py` those from its own package.
- In a stub (`.pyi`) without one, only `x as x` and `from m import *`.
- Under `if TYPE_CHECKING:`, only what `__all__` lists or `x as x` names.

Other imports are not documented. Modules whose names start with `_` are
read only for what others export of them.

It brings the `py` domain:

- **Constructs** (each with `py:<construct>` and `py:auto-<construct>`):
  `module` (a scope), `class`, `exception`, `function`, `method`,
  `class-method`, `static-method`, `property`, `attribute`, `variable`,
  `constant`, `type-alias`, `decorator`. Packages are modules, enums
  classes and their members attributes; `@classmethod` and
  `@staticmethod` methods are class and static methods. Python has no
  constants: a `constant` is a module variable named in ALL_CAPS, which
  `py:auto-variable` takes too, and `py:auto-constant` only those.
  Exceptions and decorators are classes and functions to a static read,
  so `py:auto-exception` takes any class and `py:auto-decorator` any
  function.
- **Scope directive:** `py:current-module`.
- **Roles:** `py:func` (functions and methods of every kind), `py:class`
  and `py:exc` (classes and exceptions), `py:attr` (attributes and
  properties), `py:data` (variables and constants), `py:const` (variables,
  constants and attributes), `py:mod`, `py:type` (type aliases), `py:obj`.
- **Aliases:** the role `py:meth` (`py:func`); the directives
  `py:currentmodule` (`py:current-module`), `py:data` (`py:variable`),
  `py:classmethod`, `py:staticmethod`, `py:automodule`, `py:autoclass`,
  `py:autoexception`, `py:autofunction`, `py:automethod`,
  `py:autoproperty`, `py:autoattribute`, `py:autodata`
  (`py:auto-variable`) and `py:autodecorator`.

| Setting | Default | Meaning |
|---|---|---|
| `paths` | (required to place items) | Packages (directories) and modules (`.py`, `.pyi`) to document, relative to the project directory; `{ path, doc_format, doc_style }` sets the syntax of the docstrings under a path, and `{ module }` names an [installed native module](#native-extension-modules). |
| `python` | that of the environment lsdocs is installed in with pip | The Python that loads [native extension modules](#native-extension-modules): a command, or the path of an interpreter or an environment, relative to the project directory. `""` loads none. |

It takes the [settings of every apidoc plugin](#api-documentation) too;
its `doc_format` is `rst` and its `doc_style` is `sphinx`. The plugin SDK's [Python API](https://lsdocs.github.io/lsdocs-plugin-sdk/) is made by it.

### Native extension modules

A compiled module (`.pyd`, `.so`) has no source to read, so Python loads it,
in a process of its own, and says what is in it:

```toml
# .config/lsdocs/python/settings.toml
paths = ["src/geo", { module = "geo_native._core" }]
python = ".venv"
```

What is documented depends on the files beside the module:

| Files | What is documented |
|---|---|
| A `.py` file | That file, without loading the module. |
| A stub (`.pyi`) | The stub, with the module's docstrings where it has none. |
| Neither | The module, as Python sees it. |

If a stub and its module differ (a function, class or property that the module
does not have, or other parameters), a warning lists how, and only the stub is
used.

**Which Python.** `python` is a command, or the path of an interpreter or an
environment. It has to be Python 3.11 or later, and one that can import the
module. Without the setting, it is the Python of the environment that lsdocs
is installed in with pip. A Python that is only on `PATH` is not taken, as
loading a module runs the project's code; `python = ""` loads none. A module
that cannot be loaded gives a warning, not an error.

**Installed modules.** An entry `{ module = "geo_native._core" }` is a module
Python can import but that has no file in the project, such as one a build
installs into the environment.

**Signatures** are those Python knows of a function, or those its docstring
starts with, as pybind11, nanobind and Cython write them, with their overloads.
A function with neither is shown as `f(...)`. A default that is an object is
shown by its type (`style=InstanceOf[Style]`), and a member of an enum by its
name (`color=Color.RED`).

## apidoc-typescript

Documents TypeScript and JavaScript from their source (`.ts`, `.tsx`,
`.d.ts`, `.js`, ...), types as written, without the type checker: what
each module exports (functions, classes, interfaces, type aliases, enums,
constants, namespaces). Doc comments are Markdown with
[JSDoc's and TSDoc's tags](#doxygen-and-jsdoc-comments), and
`{@link Name}`, `{@linkcode Name}` and `{@linkplain Name}` are references.
A class and an interface of one name are one item, shown as the class with
the members of both. An item exported only under another name
(`export { Shape as Figure }`) is documented by that name; one exported by
several, by its own if that is one of them.
Members marked `private` or `#private`, and items tagged `@internal`,
`@private`, `@hidden` or `@ignore`, are left out unless `private = true`.
The implementation of an [overloaded function](#api-documentation) is not
shown, but its comment is if no overload has one.

What a module [re-exports](#api-documentation) is documented too
(`export { x } from "./x"`, `export * from`, `export * as ns from`,
`import` and then `export`, and `export =`), so the entry file of a package
is enough:

```toml
# .config/lsdocs/typescript/settings.toml
paths = [{ path = "src/index.ts", module = "my-package" }]
```

The files it exports from are read as well, and what they define is named
after the package (`my-package.Square`). A file that `paths` names is a
module of its own, and its items are documented there. A default export
without another name is called `default`.

Relative specifiers are followed, and path aliases:

- `paths` and `baseUrl` of the nearest `tsconfig.json` or `jsconfig.json`
  (`export * from "@/shapes"`), with the configs it names in `extends` and
  `references`. One extended from a package is not read.
- `imports` of the nearest `package.json` (`export * from "#shapes"`). An
  entry has to lead to the source, not to compiled files.

Nearest means in the file's directory or above it, up to the root of the
repository. What is exported from a package is listed as it is written,
unless `paths` names the package's source files.

It brings the `ts` domain:

- **Constructs** (each with `ts:<construct>` and `ts:auto-<construct>`):
  `module` and `namespace` (scopes), `class`, `interface`, `function`,
  `method`, `property`, `variable`, `type-alias`, `enum`. A `const` is a
  variable, a class field a property, a constructor a method; enum
  members are placed with their enum.
- **Scope directive:** `ts:current-module`.
- **Roles:** `ts:func` (functions and classes), `ts:meth`, `ts:class`,
  `ts:interface`, `ts:type` (type aliases, classes, interfaces and
  enums), `ts:enum`, `ts:attr` (properties, fields and enum members),
  `ts:data` (variables), `ts:mod` (modules and namespaces), `ts:obj`.
- **Aliases:** the directives `ts:currentmodule` (`ts:current-module`),
  `ts:data` (`ts:variable`) and `ts:attribute` (`ts:property`).
- **`js`** is another name for the domain: `js:` directives and roles
  are `ts`'s. A `js` reference the plugin leaves to transform-links
  searches `ts`, then `js`, so a Sphinx JavaScript inventory's objects
  (through [ext-ref](#ext-ref)) stay reachable.

| Setting | Default | Meaning |
|---|---|---|
| `paths` | (required to place items) | Files and directories, relative to the project directory; `{ path = "src/index.ts", module = "my-package" }` names a module, and `{ path, doc_format, doc_style }` sets the syntax of the doc comments under a path. |

It takes the [settings of every apidoc plugin](#api-documentation) too.
The plugin SDK's [TypeScript API](https://lsdocs.github.io/lsdocs-plugin-sdk/)
is made by it.

## apidoc-rust

Documents Rust crates from rustdoc's JSON output: it runs `cargo rustdoc`
for each crate with a nightly toolchain (the JSON output is unstable, so
the plugin names one that writes the format it reads: install it with
`rustup toolchain install nightly-2026-11-14`) and reads what rustdoc
wrote. Types, paths and re-exports are rustdoc's, so they are exact;
like `cargo doc`, it builds the crate's dependencies and runs its build
scripts and procedural macros.

A module has its structs, enums, unions, traits, functions, macros,
constants, statics and type aliases, with fields, variants, inherent
methods, the traits a type implements and a trait's implementors. Items of
private modules are documented where they are re-exported.

Doc comments are Markdown, read by the project's own parser: headings
(`# Examples`) are sections where they are written, and directives work.
Write a directive with colons (`:::{rs:auto-group} helpers`, closed by
`:::`): rustdoc takes a backtick fence for code, warns about its `{...}`,
and reads no links in it. With `doc_format = "rst"`, don't underline a
heading with `~`, which rustdoc takes for code too. Two things are Rust's
own:

- Intra-doc links (`` [`Point`] ``) become references to items the plugin
  documents, in any of its crates, and links to other crates' rustdoc pages
  (the standard library's, or docs.rs). A role (`` {rs:struct}`Point` ``)
  works too.
- A code block without a language, or with only the words of Rust's
  documentation tests (`no_run`, `ignore (needs a network)`), is Rust, and
  Rust blocks are shown without their hidden `# ` lines. This goes for
  fences and `code-block` directives, whose `emphasize-lines` counts the
  lines shown.

It brings the `rs` domain:

- **Constructs** (each with `rs:<construct>` and `rs:auto-<construct>`):
  `module` (a scope), `struct`, `enum`, `variant`, `union`, `trait`,
  `function`, `method`, `field`, `constant`, `static`, `type-alias`,
  `macro`. Derive and attribute macros are macros, trait aliases traits,
  extern types type aliases; a re-export of an item documented elsewhere
  is what it re-exports.
- **Scope directive:** `rs:current-module`.
- **Roles**, rustdoc's intra-doc link prefixes, taking what rustdoc's
  take: `rs:fn` and `rs:method` (functions and methods), `rs:mod`,
  `rs:struct`, `rs:enum`, `rs:union`, `rs:trait`, `rs:macro`, `rs:field`,
  `rs:variant`, `rs:static`, `rs:const` (constants), `rs:type` (type
  aliases, structs, enums, unions and traits), `rs:obj`.
- **Aliases:** the directive `rs:currentmodule` (`rs:current-module`).

| Setting | Default | Meaning |
|---|---|---|
| `crates` | (required to place items) | Crates, relative to the project directory: a crate's directory (or `Cargo.toml`), a JSON file rustdoc wrote, or `{ path, package, features, all_features, no_default_features }`. An entry also takes `doc_format` and `doc_style`, for the doc comments under its path. |
| `toolchain` | `"nightly-2026-11-14"` | The toolchain cargo runs with (`cargo +<toolchain>`); `""` for cargo as found. |
| `target_dir` | cargo's | Where cargo builds, relative to the project directory. |

It takes the [settings of every apidoc plugin](#api-documentation) too
(`private` passes `--document-private-items`). The plugin SDK's [Rust API](https://lsdocs.github.io/lsdocs-plugin-sdk/)
is made by it.

## apidoc-clang

Documents C, C++ and [Objective-C](#objective-c) from their headers with
libclang, which parses them as a compiler would: types and templates are
clang's, nothing is compiled. One plugin hosts these languages, with the `c`,
`cpp` and `obj-c` domains. libclang (10 or later) is loaded when the plugin
runs, so it must be installed: see [Installing libclang](#installing-libclang).

```toml
# .config/lsdocs/clang/settings.toml
paths = ["include/mylib", { path = "include/compat", language = "cpp" }]
args = ["-DMYLIB_API="]
extensions = { h = "cpp" }
```

**Header languages.** A header's language is the one its extension maps
to: `.h` is C; `.hh`, `.hpp`, `.hxx`, `.h++`, `.ipp` and `.tpp` are C++.
`extensions` changes or adds mappings for the whole project (`{ h = "cpp"
}` for a C++ project whose headers are `.h`); a `paths` entry's
`language` sets it for every header at or below that path, and wins over
`extensions`. A directory documents only the files whose extension is
mapped: others (sources, READMEs) are skipped silently, header-like ones
(`.inl`, `.inc`, `.ixx`, ...) with a warning. A header listed on its own
is documented if its extension is mapped or its entry names a
`language`, else skipped with a warning. Each header is parsed once, in
its language (`-x c -std=c17` or `-x c++ -std=c++20`, then `args`, then
`c_args` or `cpp_args`; see also [Objective-C](#objective-c)), and its items are that language's domain's.

**Items and names.** What a header declares itself is documented:
namespaces (one opened in several headers is one namespace), classes, structs and unions with their
fields, methods and constructors, enums, functions and templates,
variables and constants (templates of them too), typedefs and aliases (a
typedef of an anonymous struct is that struct) and macros. Private and protected
members, `detail`, `details`, `internal` and `impl` namespaces, and items
whose comment has a line starting with `\private`, are left out unless
`private = true`. So is what is between `\cond` and `\endcond`, declarations
or part of a comment, and the text from `\internal` to `\endinternal`, or to
the end of the comment; the item too, if that is all of its text or if a
line with only `\internal` ends the comment.
Names carry no header: C has one global namespace and C++ qualifies names by
namespaces and classes only, so `add` declared in `mylib/foo.h` is
`add` (anchor `c.add`).

Doc comments (`/** */`, `/*! */`, `///`, `//!`, `///<`) are Markdown with
[Doxygen's commands](#doxygen-and-jsdoc-comments). A code block
without a language is in that of its header. An override without a
comment shows the overridden method's. As in Doxygen, a comment holding
`\file`, `\dir`, `\page`, `\mainpage`, `\name`, `\defgroup`,
`\addtogroup` or `\weakgroup` is not that of the declaration below it.

**Specializations.** A specialization of a class, struct, union or variable
template is an item of its own if it has a doc comment, with its own
signature and members. So is a partial one:

```cpp
/** A list of values. */
template <class T> struct Vec { /* ... */ };

/** Keeps eight values in a byte. */
template <> struct Vec<bool> {
  /** The number of bytes. */
  int bytes() const;
};

/** Does not own what its values point to. */
template <class T> struct Vec<T *> { /* ... */ };
```

Its name has the arguments as they are written, and spaces in them make no
difference:

````md
```{cpp:auto-struct} Vec<bool>
```

{cpp:struct}`Vec< bool >` and {cpp:func}`Vec<bool>::bytes`
````

`Vec` lists its documented specializations, as links to those that are on a
page. A specialization of another library's template is in that library's
namespace: `template <> struct std::hash<Id>` is `std::hash<Id>`. One without
a doc comment is left out, as are explicit instantiations (`template struct
Vec<int>;`), and one of a private template is private. A specialization of a
function is an [overload](#api-documentation) of it.

**What a macro declares.** A function, method, variable or typedef that a macro
of your own declares is documented if there is a doc comment above the macro's
use. If one use declares several, the comment is that of each:

```cpp
#define BINARY(name) int name(int a, int b)

/** Adds. */
BINARY(add);
```

This is the function `add`, shown as `int add(int a, int b)`. Without a comment
it is left out. Classes, structs and enums from a macro always are.

**Deprecated items.** What an attribute deprecates is shown as deprecated, with
the reason, as if its comment had `\deprecated`:

```cpp
#define GEO_OLD(why) __attribute__((deprecated(why)))

[[deprecated("Use `area(Shape)`.")]] double area(double, double);
double area(Shape);
GEO_OLD("Since 2.0.") void reset();
```

`__declspec(deprecated)` and macros that stand for such an attribute do the
same. Of overloads, only those that have the attribute are marked. The
signature leaves out the attribute, but not what else an attribute says.

**A header's own comment.** The comment with `\file` documents the header:

```c
/** \file
 * Vectors, and how to add them.
 */
```

The header's [generated page](../guide/api-pages.md) shows it. On a page of
yours, `c:auto-header` (`cpp:auto-header` for a C++ header) places the header
with what it declares outside of namespaces, or, with `:no-members:`, only
its `#include` line and its comment:

````md
```{c:auto-header} geo/vec.h
:no-members:
```
````

The name is the one the header is included by. `c:obj` (`cpp:obj` for a C++
header) and `\ref` link to it by that name too.

**References in comments.** `\ref name`, `\ref name "title"`,
`\link name text \endlink` and `#name` link to an item, and are a warning
if there is none. As in Doxygen, plain text links too: `name()`, `::name` and
`a::b` lead to the item of that name, and stay text if there is none. Names
are looked up from the item the comment was written for, then outwards.

`\ref` and `\link` also take the name of a `\section`, `\subsection`,
`\subsubsection`, `\paragraph` or `\anchor` in the comments of any header,
which wins over an item of that name:

```c
/** Opens a file. Close it with close_file().
 *
 * \section modes Opening modes
 * The mode is a sum of flags.
 */
int open_file(const char *path, int mode);

/** Closes a file. See \ref modes for how it was opened. */
int close_file(int file);
```

The labels of pages are not among them. A page links to a section or an
anchor of a comment with [sphinx-addons](#sphinx-addons)' `ref`:
`` {ref}`modes` ``.

**Comments away from their item.** A comment that names an item documents
that item, wherever it is in the header, and not the declaration below it:

```c
/** \fn int open_file(const char *path)
 * Opens a file.
 */
```

The commands are `\fn`, `\var`, `\def`, `\typedef`, `\class`, `\struct`,
`\union`, `\enum`, `\namespace` and `\concept`. A name the header does not
declare is a warning. In C++, parameters after the name of a function say
which overload the comment is about, by their types: `\fn void move(Vec)`.
If no overload has them, that is a warning and the comment is not used.
Without parameters it is about the function, all its overloads included.
`\struct Vec<bool>` and `\fn int Vec<bool>::bytes()` name a specialization
and its member, if the specialization has a comment too. `Vec<T>`, with the
template's own parameter, is the template.

**Groups in braces.** The items between `@{` and `@}` (or `\{` and `\}`) are
in the group of the `\defgroup`, `\addtogroup`, `\weakgroup` or `\ingroup`
that opens them:

```c
/** \defgroup io Input and output
 * @{ */
int open_file(const char *path);
int close_file(int file);
/** @} */
```

`c:auto-group` places them by the group's name, `io`, below its title, "Input
and output", and what else the comment of the `\defgroup` says. The members of a class
or struct in the braces are not in the group on their own.

**C from C++.** A C++ reference the `cpp` domain lacks falls back to
`c`, then `obj-c`, in pages and doc comments alike, so a C++ doc comment's
`\ref` reaches a function of a C header. An item in an `extern "C"`
block of a C++ header (in a namespace there too, but not a record's
members) is a `cpp` item and also a `c` one, by its unqualified name, at
the same page and anchor, so `c` roles and other projects' C references
find it. The block may be opened by a macro, such as `__BEGIN_DECLS`.

The `c` domain:

- **Constructs**, each with `c:<construct>` and `c:auto-<construct>`:
  `header`, `function`, `struct`, `union`, `enum`, `enumerator`, `member`, `variable`,
  `type-alias`, `macro`. Methods, constructors, destructors and
  conversion functions are functions, constants variables, and an
  anonymous enum's constants enumerators. C names are global: there is
  no scope directive.
- **Roles:** `c:func`, `c:member`, `c:var` and `c:data` (members and
  variables), `c:macro`, `c:struct`, `c:union`, `c:enum`, `c:enumerator`,
  `c:type` (type aliases, structs, unions and enums), `c:obj`.
- **Aliases:** the directives `c:var` (`c:variable`) and `c:type`
  (`c:type-alias`).

The `cpp` domain:

- **Constructs:** C's, plus `namespace` (a scope), `class`, `enum-class`,
  `enum-struct` and `concept`, each with `cpp:<construct>` and
  `cpp:auto-<construct>`.
- **Scope directive:** `cpp:current-namespace`.
- **Roles:** C's, plus `cpp:class`, `cpp:concept` and `cpp:any` (any
  object of `cpp`, then of `c` and `obj-c`). `cpp:class` and `cpp:struct` take
  classes and structs alike, `cpp:enum` scoped enums too.
- **Aliases:** C's (`cpp:var`, `cpp:type`).

| Setting | Default | Meaning |
|---|---|---|
| `paths` | (required to place items) | Headers and directories, relative to the project directory; a directory is also an include directory. `{ path, language = "cpp" }` sets the language (`c`, `cpp`, `obj-c` or `obj-cpp`) of every header at or below the path, and `{ path, doc_format, doc_style }` the syntax of their doc comments. |
| `extensions` | `{}` | Header extensions (without the dot) and their languages, over the defaults: `{ h = "cpp", inl = "cpp" }`. |
| `args` | `[]` | Compiler arguments for every header, after those of its language (`-x c -std=c17`, `-x c++ -std=c++20`): `["-Ithird_party", "-DLIB_API="]`. |
| `c_args`, `cpp_args`, `obj_c_args` | `[]` | Compiler arguments for the headers of one language only, after `args`: `cpp_args = ["-std=c++17"]`. Objective-C++ headers get `cpp_args`, then `obj_c_args`. |

It takes the [settings of every apidoc plugin](#api-documentation) too;
`primary` is `"c"`, `"cpp"` or `"obj-c"`.
lsdocs-apidoc-clang's [C and C++ samples](https://lsdocs.github.io/lsdocs-apidoc-clang/)
are made by it.

### Objective-C

apidoc-clang documents Objective-C and Objective-C++ headers too. A setting
says which they are, since `.h` alone is C:

```toml
# .config/lsdocs/clang/settings.toml
paths = ["include"]
extensions = { h = "obj-c", hh = "obj-cpp" }
obj_c_args = ["-DKIT=1"]
```

If only some of the headers are, name them by path:
`paths = ["include", { path = "include/mac", language = "obj-c" }]`.

Classes, protocols, categories, methods, properties and instance variables
are items of the domain `obj-c`, and so is the C of an Objective-C header:
its functions, enums, blocks and macros. Place these with directives of
`obj-c`; roles of `c` find them too. The domain has the directives and roles of `c`, and these:

| Directive | Auto directive | Roles |
|---|---|---|
| `obj-c:class` | `obj-c:auto-class` | `obj-c:class` |
| `obj-c:protocol` | `obj-c:auto-protocol` | `obj-c:protocol` |
| `obj-c:category` | `obj-c:auto-category` | `obj-c:category` |
| `obj-c:method` | `obj-c:auto-method` | `obj-c:meth`, `obj-c:instance-meth` |
| `obj-c:class-method` | `obj-c:auto-class-method` | `obj-c:meth`, `obj-c:class-meth` |
| `obj-c:property` | `obj-c:auto-property` | `obj-c:prop` |
| `obj-c:ivar` | `obj-c:auto-ivar` | `obj-c:ivar` |

In directives and roles, `obj-cpp` is another name for the domain:
`obj-cpp:class` is `obj-c:class`. The language of its code blocks is `objective-c`.

**Methods.** A method is named by its class and its selector, colons
included. Pages, comments and the settings `groups` and `pages.exclude` can
write it in three ways:

````md
```{obj-c:auto-method} Shape.drawIn:at:
```

{obj-c:meth}`Shape::drawIn:at:` and {obj-c:meth}`-[Shape drawIn:at:]`
````

If a class has both `+count` and `-count`, the sign says which one is meant:
`+[Shape count]` or `-[Shape count]`. Without a sign, `obj-c:meth` leads to the
one declared first, and `Shape.count` in the settings is both. `obj-c:class-meth`
and `obj-c:instance-meth` find only one kind. `obj-c:auto-method` places
instance methods only, `obj-c:auto-class-method` class methods.

If there is no such method, `-[Shape name]` is the property `name`, for
`obj-c:meth` too. In the settings it is the method and the property.

**Categories.** A category is an item of its own, `Shape(Area)`, and its class
lists it. Its methods are named as the class's, `Shape.area`. The members of
a class extension, `@interface Shape ()`, are shown with the class's: if the class is not documented,
neither are they. A method the class declares too is shown only there.

**Doc comments** are read as those of C and C++ are, and:

- `-[Shape drawIn:at:]` and `+[Shape shapeNamed:]` in the text are links to the
  method, without a command.
- `\protocol`, `\category` and `\property` name the item a comment documents,
  as `\class` and `\fn` do.
- `@abstract` and `@discussion` are read as `@brief` and `@details`.
- A method or property without a comment shows that of the one it overrides in
  a class its class is based on, or else that of a protocol, or else that of a
  category of these classes.

**What is shown.** Instance variables are shown if they are `@public`, the
others only with the setting `private`. The accessors of a property are items only if they are declared.
Signatures leave out attributes and macros after a name, such as
`NS_SWIFT_NAME(...)`. What `API_DEPRECATED("Use b.", ...)` or a `deprecated`
attribute marks is shown as deprecated, with the reason if there is one. Methods and
properties that a macro of your own declares are documented if there is a doc
comment above its use.

**Apple's headers** are not needed. Without them, the plugin knows the common
macros and types itself (`NS_ENUM`, `NSString`), and a warning names the
headers it did not find. While one is missing, other errors in your headers are
not reported. To have it read a framework's, say where they are with
`-isysroot`, `-F` or `-isystem` in `obj_c_args`. Outside of macOS, an SDK needs
a target too: `["-isysroot", "/path/to/MacOSX.sdk", "-target",
"arm64-apple-macos13"]`. `@import` needs `-fmodules`. Comments of headers found
by `-isysroot` or `-isystem` are inherited only with
`-fretain-comments-from-system-headers`.

**Objective-C++.** In a header of the language `obj-cpp`, classes, protocols
and categories are items of `obj-c`, and all else, its C too, is of `cpp`.
If the header has something for both, place it once for each:

````md
```{obj-c:auto-header} kit/Trail.hh
```

```{cpp:auto-header} kit/Trail.hh
```
````

Types in signatures and names in comments lead to the items of both. If both
have an item of that name, that of the comment's own domain goes first. On a
page, link to the C++ ones with roles of `cpp`: those of `obj-c` find only
some.

### Installing libclang

| System | Command |
|---|---|
| Windows | `winget install LLVM.LLVM` |
| macOS | `xcode-select --install` (the Command Line Tools have it), or `brew install llvm` |
| Debian, Ubuntu | `sudo apt install libclang-dev` |
| Fedora | `sudo dnf install clang-devel` |
| Arch | `sudo pacman -S clang` |

lsdocs looks for it where these put it, and through `llvm-config`. If it
is elsewhere (Homebrew's `llvm` is not linked into the usual places), set
`LIBCLANG_PATH` to the directory holding it:
`LIBCLANG_PATH="$(brew --prefix llvm)/lib"`.

## apidoc-lua

Documents Lua from its source: Lua 5.1 to 5.5 and LuaJIT, with the
annotations of the Lua language servers (LuaCATS: `---@param`, `---@class`,
...) or the [comments of LDoc](#ldoc-comments). It runs no code and needs no Lua
installed.

```toml
# .config/lsdocs/lua/settings.toml
paths = ["src"]
```

`src/shapes/init.lua`, the module `shapes`:

```lua
--- Shapes.

--- A shape with four equal sides.
---@class Square: Shape
---@field side number Its length.
local Square = {}

--- Scales it.
---@param by number By how much.
---@return Square scaled The new one.
function Square:scale(by) end

local M = { Square = Square }

--- The area.
---@param s Square
---@return number
function M.area(s) end

return M
```

````md
```{lua:auto-class} Square
```

{lua:func}`shapes.area` takes a {lua:class}`Square`, which {lua:meth}`Square:scale` makes larger.
````

**Modules** are named by their path: `src/shapes/round.lua` in `src` is
`shapes.round`. `---@meta name` in a file names it instead. The first doc
comment of the file is the module's if a blank line follows it, else the one
over the table the file returns.

What that table holds are the module's members, by the module's name
(`shapes.area`). Those of a `---@meta` file are its globals too, by their own
names.

**Classes, aliases and enums** go by the name in their annotation: `Square`,
not `shapes.Square`. They belong to the module of the file that declares
them, whether it returns them or not. If that module holds the class,
`shapes.Square` is another name for it. The members of a class are its
`---@field`s and what is assigned to the variable below the annotation. A class
declared in several files has the members of all, and belongs to the module of
the first, in the order of their paths.

A class with the name of its module, such as `---@class shapes` over the table
that `shapes.lua` returns, is that module: place it with `lua:auto-module`, and
link to it with `lua:mod`.

**Names in other modules.** What a module, or a class or table in it, takes from
another module is documented once, and every other name of it is a link:

- What is public where it is written has its name from there. With
  `M.area = require("shapes.round").area` in `shapes`, that is
  `shapes.round.area`, and `shapes.area` is another name of it.
- What is private by its name, or by its file, has the name it is taken as.
  With `M.area = require("shapes._impl").area`, that is `shapes.area`. If
  several modules take it, it is in the one with the shortest path; a name in a
  class or table counts only if no module takes it.
- A class or enum keeps the name in its annotation, and belongs to the module
  that takes it if it or its file is private. A name inside the private module,
  such as `---@class shapes._impl.Square`, becomes `shapes.Square`, or
  `Z.Square` if a class `Z` takes it.
- A module can be taken whole: `M.round = require("shapes.round")` is a link to
  it, and with `M.impl = require("shapes._impl")` it is the module
  `shapes.impl`. A class or table gives a private module no name, unless the
  class has the name of its module (`---@class shapes`).

Directives and roles take any of the public names. A doc comment over the new
name of a private function, value or module replaces its own; a class or enum
keeps its own. A name of a function or value that has a type of its own
(`---@type`, or a `---@field` of its class) is documented by that, and is no
link.

Only the name is listed for:

- an item marked `---@private`, `---@package` or `---@protected`, unless its
  own name starts with `_`;
- an item whose module is not in `paths`;
- a private module that only a class takes;
- an alias of a private file, which is documented only if its module is taken
  whole.

A table leaves out the names of marked items and private modules, and the
others if they have no doc comment.

A module that returns another one (`return require("shapes.round")`) does not
have its members.

**Private** is what is marked `---@private` or `---@package`, names starting
with `_`, and the files of a directory with such a name, but for `---@meta`
files. That and what is `---@protected` is left out unless `private = true`,
or a public module, or a class or table in one, takes it as said above.

**Annotations** are shown so:

| Annotation | Shown as |
|---|---|
| `@param`, `@return`, `@generic`, `@type`, `@async` | The signature, and their text. |
| `@overload fun(...)` | An [overload](#api-documentation); of a class, "Operators". |
| `@class A: B`, `@field` | The class with its bases, and a field. A field declared again with another `fun(...)` is an overload. |
| `@alias A`, `@enum A` | The type, or the values of the table. |
| `---\| "x" # text` | A value of the type, in a list if one has a text. |
| `@operator add(B): C` | `A + B: C` under "Operators". |
| `@deprecated`, `@see` | A deprecation notice, "See also". |
| `@version` | "Lua version". |
| `@diagnostic`, `@cast`, `@as`, `@module`, `@source`, `@nodiscard`, `@return_cast`, `@namespace`, `@using`, `@language` | Nothing. |
| any other | What [`jsdoc`](#doxygen-and-jsdoc-comments) makes of it. |

The text is Markdown. `[text](lua://Square)` links to an item. The text of an
annotation in this table goes on over the next lines, up to a blank one
(`---`); what follows is the description again. That of any other tag ends at
the next tag.

Signatures, fields and operators come from the annotations in every
`doc_style`. The text of `@param` and the other tags is made into sections by
`jsdoc` and `doxygen` only: another style, or dialect preset, shows it with its
tag (`@param by By how much.`).

Types are what the annotations say; none are inferred from the code. What a
function adds to a table when it runs, such as `self.side = side` in a
constructor, is not seen: write a `---@field` for it.

It brings the `lua` domain:

- **Constructs** (each with `lua:<construct>` and `lua:auto-<construct>`):
  `module` (a scope), `class`, `function`, `method`, `field`, `variable`,
  `alias`, `enum`. A method is a function written with a colon;
  `Square:scale` and `Square.scale` name the same one.
- **Scope directive:** `lua:current-module`.
- **Roles:** `lua:func` (functions, methods and classes), `lua:meth` (methods
  and functions), `lua:class`, `lua:field`, `lua:data` (variables and fields),
  `lua:alias`, `lua:enum`, `lua:type` (classes, aliases and enums), `lua:mod`,
  `lua:obj`.

| Setting | Default | Meaning |
|---|---|---|
| `paths` | (required to place items) | Directories and `.lua` files, relative to the project directory; `{ path, doc_format, doc_style }` sets the syntax of the doc comments under a path. |
| `version` | `"5.4"` | The Lua the source is written in: `"5.1"`, `"5.2"`, `"5.3"`, `"5.4"`, `"5.5"` or `"jit"`. |

It takes the [settings of every apidoc plugin](#api-documentation) too; its
`doc_format` is `md` and its `doc_style` is `jsdoc`.

### LDoc comments

LDoc has tags with the names of LuaCATS annotations that mean something else
(`@type`, `@alias`, `@param`), so a setting says that the comments are LDoc's,
for all paths or for one:

```toml
# .config/lsdocs/lua/settings.toml
paths = ["src", { path = "src/old", annotations = "ldoc" }]
```

`annotations = "ldoc"` on a line of its own is for all of them. The default is
`"luacats"`; a file whose comments have a tag only LDoc has (`@tparam`,
`@section`, ...) is then reported.

```lua
--- Shapes.
-- @module shapes
local M = {}

--- Converting shapes.
-- Each of these makes a new shape.
-- @section convert

--- Scales a shape.
-- @tparam Square s the shape
-- @number[opt=2] by how much
-- @treturn Square the new one
function M.scale(s, by) end

return M
```

is `shapes.scale(s: Square, by: number = 2): Square`, and this shows it below
"Converting shapes" and the text of that section:

````md
```{lua:auto-group} convert
```
````

A comment is `---` and all the lines after it, or `--[[-- ... ]]`. There may be
blank lines between it and its code. The first one of a file is the module's if
a blank line follows it. The text is Markdown.

| Tag | Shown as |
|---|---|
| `@param`, `@tparam type`, `@string`, `@number`, `@int`, `@bool`, `@func`, `@tab`, `@thread` | The signature, and their text. After the tag, `[opt]` is an optional parameter, `[opt=2]` its default and `[type=ty]` its type. |
| `@return`, `@treturn type` | The signature, and their text. `@return[1]` and `@return[2]` make a signature for each number, and `@error` one that returns `nil` and a string. |
| `@usage`, `@raise`, `@see` | An example, what it raises, "See also". |
| `@release`, `@fixme`, `@warning` | Sections of these names. |
| `@local`, `@private` | Nothing: the item is private. |
| `@{name}`, `@{name\|text}` | A link to the item. |
| `@module name`, `@script name` | The module of the file, by that name. |
| `@submodule name` | More of the module `name` of another file. |
| `@classmod Name` | A class, which the file returns. |
| `@type Name` | A class of the module, `shapes.Name`. |
| `@section name` | A [group](#api-documentation). |
| `@within name` | Nothing: the item is in that group, whatever section or type is around it. |
| `@table name`, `@field name`, `@tfield type name` | A variable, and what is in it. |
| `@function name`, `@lfunction name` | A function; a private one with `@lfunction`. |
| `@static`, `@constructor` | A function in a `@type` that is no method. |
| `@alias name` | Nothing: the module is in the table `name`, if the file returns none. |
| `@export`, `@pragma`, `@set`, `@classmethod`, `@annotation`, `@charset`, `@include`, `@comment` | Nothing. |
| any other | What [`jsdoc`](#doxygen-and-jsdoc-comments) makes of it. |

- **Sections.** The first word after `@section` is the name of the group. The
  first sentence of the comment is its title, and the rest its text. All items up
  to the next `@section` or `@type`, or to `@section end`, are in it. `@within`
  takes the name of a section or its title; any other name is a group too.
- **Types.** What is documented after a `@type`, up to the next `@section` or
  `@type` or to `@type end`, is in the class, as is what the code puts in the
  table of that name.
- **Names.** A comment that names its item (`@function area`, `@table options`)
  documents that name even if no code has it.
- **Comments in the code.** Without a tag for them, a comment beside a parameter,
  or beside a field of a table, is its text. One word before a colon is its type:

  ```lua
  --- Scales a shape.
  function M.scale(
    s, -- Square: the shape
    by -- number: how much
  ) end
  ```
- **Files that return nothing** are modules of their documented globals.
  `module("shapes")` names the module, as `@module` does.

Comments with `@factory`, `@topic`, `@example` or `@file` are not read, nor is
`config.ld`: a project's own tags are unknown, and there is no colon style
(`string: name`). A name in backticks is no link.

## transform-toc

Writes each page's table of contents as page data: the `toc` metadata, a
list of `{ id, title, level, children }` entries for the page's sections
(nested by heading level), which themes show. API items are listed too,
among the sections they are in, and so are the sections in their doc
comments; [another plugin's nodes](../reference/document-tree.md#nodes-in-the-table-of-contents)
can be. A first section with a level
1 heading is the page title and is not an entry. Pages with nothing to
list get no `toc`.

| Setting | Default | Meaning |
|---|---|---|
| `depth` | `3` | The deepest heading level listed. API items are listed whatever it is. |
| `inline` | `false` | Also insert a list of links to the sections into the page, after its first title (a `toc` node), without API items. Themes that show `toc` themselves leave it off. |

## transform-links

Checks links between pages, resolves cross-references, fills in the text
of empty links (the title of their target, or the name of an anchor without
one), and can list the pages linking to each page.

| Setting | Default | Meaning |
|---|---|---|
| `check` | `true` | Report links to missing files and anchors. |
| `backlinks` | `false` | Add a list of the pages linking here to each page. |
| `backlinks_title` | `"Pages linking here"` | The heading of that list. |
| `prefer` | `"local"` | Which wins when a name is both this project's and another project's: `"local"` or `"external"`. |

**Resolving.** Plugins that know objects (sphinx-addons, the apidoc
plugins, ext-ref) write them to the `link-targets` collection; the
plugins that handle roles turn each reference into a `pending_reference`
(see [Links between documents](../reference/document-tree.md#links-between-documents)),
which transform-links resolves. It writes a `std:label` entry for every
anchor itself, with `priority` 1: a label declared with that name wins over a
heading that happens to have it as its id. Each entry is a record:

| Field | Shape | Meaning |
|---|---|---|
| `domain` | `string` | `py`, `cpp`, ..., or `std` for labels, terms and documents. |
| `kind` | `string` | The object type: `function`, `class`, `label`, `doc`, ... |
| `name` | `string` | The name references use (`os.path.join`, a label). |
| `target` | `target` | A document and anchor of this project, or an external `url`. |
| `title` | optional `inline` | What an untitled reference shows. |
| `priority` | optional `integer` | Lower wins among matches (missing is `0`). |

**Roles.** What a role takes is not transform-links' to know: the
plugins that declare a domain's roles (the apidoc plugins, ext-ref for
the domains its inventories hold, sphinx-addons for `rst`) write them to
the `link-roles` collection, one record per role:

| Field | Shape | Meaning |
|---|---|---|
| `domain` | `string` | The domain the role is written with: `cpp`. |
| `role` | `string` | The role without its domain: `func`. |
| `kinds` | `array` of `string` | The object types (entry `kind`s) it takes; empty takes any. |
| `domains` | `array` of `string` | The domains it searches, in order, its own first: `["cpp", "c", "obj-c"]`. |

```json
{ "domain": "cpp", "role": "func", "kinds": ["function"], "domains": ["cpp", "c", "obj-c"] }
```

Entries for one domain and role are united: their `kinds` together (any
kind, if one of them takes any), their `domains` in the order they first
appear. So a language plugin widens what ext-ref's entry for the same
role takes instead of hiding it. A role no entry names takes the entries
whose kind is the role's name, in its own domain. The domainless `any`
(`std:any`) takes every kind of every domain; a domain's own `any`
(`cpp:any`) is a role like the others. The `std` roles transform-links
resolves itself are its own entries: `ref` and `numref` take labels,
`keyword` keywords and labels, `option` options.

A reference matches an entry of a domain its role searches, in order,
whose kind its role takes, and whose name is the target in each
enclosing scope, innermost first, then the bare target. Among matches,
this project's entries win (see `prefer`), then the lowest `priority`, then
the first written. A plugin of your own adds targets by writing entries
of these shapes to `link-targets`, and roles to `link-roles`.

## ext-ref

Links references to other projects' objects and labels through their
Sphinx inventories (`objects.inv`, version 2, which Sphinx has written
since 1.0), as Sphinx's intersphinx does, and writes this project's own
`objects.inv` so other projects can link to it.

```toml
# .config/lsdocs/refs/settings.toml
[sphinx-inventories.python]
url = "https://docs.python.org/3/"

[sphinx-inventories.other]
url = "https://other.example/docs/"
inventory = "inventories/other.inv"
```

| Setting | Default | Meaning |
|---|---|---|
| `sphinx-inventories` | `{}` | The inventories, by name, tried in the order written: `url` is where the entries' paths start; `inventory`, where the inventory is if not `<url>/objects.inv` (a URL, or a path relative to the project directory). |
| `refresh_days` | `5` | How many days a downloaded inventory is used before it is downloaded again. |
| `timeout_secs` | `10` | How many seconds one download may take. |
| `export` | `true` | Write this project's `objects.inv` at the root of the output. |

Downloaded inventories are kept in `.lsdocs-cache/ext-ref/` (`--no-cache`
does not bypass them: delete the directory to download again). A failed
download falls back to the copy kept there, else to no inventory, with a
warning; it never fails a build, unless `-W` is given.

**References.** Besides `std:ref`, `std:doc` and `std:term` (the short
`ref`, `doc` and `term` are sphinx-addons'), ext-ref declares every
role of each domain its inventories hold (`py:func`, `cpp:class`,
`c:macro`, ...), in reStructuredText and Markdown alike, and turns them
into `pending_reference`s. It writes every inventory entry to
`link-targets`, with its URL, priority and display name, and Sphinx's
role tables for those domains (`py`, `c`, `cpp`, `js`, `rst`) to
`link-roles`, saying what object types each role takes (`py:attr` takes
attributes, properties and methods), except that `py:func` and
`py:meth` take every Python callable, as Sphinx's own lookup finds
them. [transform-links](#transform-links) resolves the references, so it
needs transform-links configured. Where an apidoc plugin declares the
same roles, their entries are united: `` :py:func:`name` `` reaches an
inventory's method with or without apidoc-python, and `` :js:func:`name` ``
a Sphinx JavaScript inventory's function with apidoc-typescript.
`` :py:func:`~pkg.mod.f` `` shows `f()`, and an untitled
`` :ref:`label` `` shows the label's title from the inventory.

**Order.** This project's objects win over an inventory's (transform-links'
`prefer` says otherwise); between inventories, the lower priority, then
the one listed first. A reference nothing resolves is reported as a
`missing-reference` warning (see [Build](../guide/getting-started.md#build)).

**This project's inventory.** The `objects.inv` it writes lists each object and label at
its page and anchor, and each page as a `doc`. Its project name and
version are `name` and `version` in `lsdocs.toml`'s
[`[project]`](../guide/configuration.md#project).

## ext-links

Roles that make links from URL templates, as Sphinx's `extlinks`. Each
link in the settings is a role:

```toml
# .config/lsdocs/extlinks/settings.toml
[links.issue]
url = "https://github.com/o/r/issues/%s"
caption = "#%s"
```

`` :issue:`12` `` (in Markdown, `` {issue}`12` ``) links to
`https://github.com/o/r/issues/12` and shows `#12`;
`` :issue:`this one <12>` `` shows `this one`.

| Setting | Default | Meaning |
|---|---|---|
| `links` | `{}` | The links, by role name: `url` (required) has `%s` where the role's text goes; `caption`, the text shown, the same way (the URL if unset). |

## transform-nav

Builds the site navigation, from the source directories, for each page:
the sidebar and the previous and next links. A directory's `index` page
names its section. Pages are ordered by `nav_order`, then file name;
`nav_title` and `nav_exclude` change a page's entry (see
[front matter](../guide/writing.md#front-matter)). If the root `index`
page lists its children in `nav_children` (as sphinx-addons does from
toctrees), the navigation follows those lists instead of the
directories. A list can hold groups with a title, as those toctree
captions make.

It collects each page's entry and headings in the `nav-entries` and
`nav-headings` collections, and the whole tree in `nav-tree`.

## transform-highlight

Highlights code blocks whose language it knows, by name or file extension
(`rust`, `rs`, `toml`, ...), with CSS classes the theme colors.

| Setting | Default | Meaning |
|---|---|---|
| `languages` | all | The languages to highlight. |
| `aliases` | none | Extra names for known languages: `{ jsonc = "json" }`. |

## render-html

Writes each page as HTML with a theme, the theme's assets, and
`sitemap.xml` when the site has an absolute `base_url`.

| Setting | Default | Meaning |
|---|---|---|
| `theme` | `"default"` | A built-in theme (`default` or `plain`), else a theme directory, relative to the project directory. |
| `math` | `"mathml"` | How formulas are written: `"mathml"`, which browsers draw without a script, or `"source"`, the LaTeX between `\(` and `\)` or `\[` and `\]`, for a script such as MathJax. See [Formulas](../guide/writing.md#formulas). |
| `math_macros` | none | LaTeX macros for every formula, in a table: `"\\R" = "\\mathbb{R}"`. The highest of `#1` to `#9` in one says how many arguments it has. |
| `theme_settings` | none | The theme's settings: `theme_settings = { footer = "..." }`. Each must be one the theme declares, of the kind of its default. |
| `overrides` | none | A directory, relative to the project directory, whose `templates/` and `assets/` replace or add to the theme's, file by file. |
| `heading_anchors` | `true` | Add a `#` link to each heading and API item with an id. |
| `sitemap` | `true` | Write `sitemap.xml`. |

It reads the `versions` collection, written by the [versions](#versions)
plugin in a versioned build, for templates' `site.version` and the
`default` theme's version picker; pages get a canonical link when the
site's `base_url` is absolute.

Other plugins add stylesheets and scripts to every page through the
`html-assets` collection: entries `{path: output-path, kind: "css" | "js"}`,
which every page links in entry order: a `js` as `<script defer>` at the end
of the head, a `css` as `<link rel="stylesheet">` after the theme's
stylesheets and before the site's `extra_css`. The plugin that writes an
entry writes its file too, to the `files` collection.

The [Themes guide](../guide/themes.md) covers choosing and setting up a
theme, overrides and writing a theme.

`default` is lsdocs' own theme: a header bar, the site navigation on
the left and the page's table of contents on the right (both in a
drawer on narrow screens), light and dark color schemes, search, and no
requests to other sites unless its settings add them. `plain` is one
stylesheet, the site navigation beside the page and the page's table of
contents as a drop-down menu.

`default` takes these `theme_settings`:

| Setting | Default | Meaning |
|---|---|---|
| `scheme` | `"auto"` | The color scheme until the reader picks one: `"auto"` (the system's), `"light"` or `"dark"`. |
| `primary` | `"indigo"` | The header's and links' color: `red`, `pink`, `purple`, `deep-purple`, `indigo`, `blue`, `light-blue`, `cyan`, `teal`, `green`, `light-green`, `lime`, `yellow`, `amber`, `orange`, `deep-orange`, `brown`, `grey`, `blue-grey`, `black`, `white`, else any CSS color. |
| `accent` | `"indigo"` | The color of hovered links and focus, from the same names (or a CSS color). |
| `font_text`, `font_code`, `font_math` | `"fontsource:Roboto@6.0.1"`, `"fontsource:Roboto Mono@6.0.1"`, `"fontsource:STIX Two Math@6.0.0"` | The fonts of text, code and formulas: `fontsource:<family>@<version>`, which is downloaded once, the path of a stylesheet of the project with `@font-face` rules, `system`, or the name of a font that the reader has or `extra_css` loads. See [Fonts](../guide/themes.md#fonts). |
| `logo`, `favicon` | `""` | The header's logo and the favicon: paths from the site root (files in the source directory are copied to the output), or URLs. |
| `language` | `"en"` | The pages' `lang`, and of the theme's labels (English where it has none). |
| `extra_css`, `extra_js` | `[]` | Stylesheets and scripts added to every page: paths from the site root, or URLs. |
| `social` | `[]` | Links in the footer: `{ icon = "mail", link = "mailto:..." }`; `icon` is `link`, `mail`, `rss`, `chat` or `code`, else an image's path or URL. |
| `footer` | `""` | The footer's text (HTML). |
| `edit_url` | `""` | An edit-this-page link: a URL with `{path}` for the page's source path, `"https://example.com/repo/edit/main/docs/{path}"`. Generated pages (`generated` metadata) get none. |
| `repo_url` | `""` | A link to the project's repository in the header, with the GitHub, GitLab, Codeberg or Bitbucket mark by host, else a generic code icon. |

`lsdocs fonts` lists the fonts of the site, and `lsdocs fonts update` writes
their newest versions into the settings file (see
[New versions](../guide/themes.md#new-versions)).

`default` searches the site in the browser: the header's search button,
or `/` or Ctrl+K, opens a dialog whose results (sections of pages,
those whose titles match first) follow the words typed, each matching
words that start with it. Arrow keys move through the results and Enter
opens one. Every page is in the index, generated ones too; a page whose
front matter says `search: false` is left out.

Its stylesheets use cascade layers, so a stylesheet in `extra_css`
overrides them without having to out-specify them; its colors,
fonts and sizes are `--lsd-` custom properties (`--lsd-primary`,
`--lsd-bg`, `--lsd-font-text`, ...).

A theme is a directory of `theme.toml`, whose `[settings]` table
declares the theme's settings with their defaults (`search = true` asks
for a search index, and `fonts` lists the settings that name a font),
`templates/`
([minijinja](https://docs.rs/minijinja) templates; each page is rendered
with `page.html`) and `assets/` (stylesheets, scripts and images, written
to `_lsdocs/` with a hash of their contents in their names). A template
in `overrides` can extend the one it replaces, as `theme/<path>`, and
replace one block:

```jinja
{% extends "theme/page.html" %}
{% block footer %}<footer>Our footer</footer>{% endblock %}
```

The default theme needs a 2024-era evergreen browser
(`light-dark()`, relative color syntax, `:has()`, import maps and module
workers; no fallbacks), and its search needs the site served over http
or https, not `file://`.

Templates see `content` (the page body, as HTML), `page.title`,
`page.source`, `page.url` (the output path), `page.metadata`,
`page.root` (the relative path to the site root), `page.nav` (from
transform-nav), `page.toc` (from transform-toc), `page.previous` and
`page.next` (the neighboring pages, `title` and `source`),
`page.canonical` (the page's absolute URL, with an absolute `base_url`),
`site.title`, `site.base_url`, `site.version` (in a versioned build),
`theme` (the theme's settings), `lsdocs.version` and,
for a theme with `search = true`, `search_index`: the path from the site
root of the index, `_lsdocs/search.json`, which lists each page's `url`
and `title` and its `sections` (`id`, `title` and `text`, without
markup).
Any of the `page` values but the first four may be missing. The `link`
filter turns a link to a source file into a link to its output
(`{{ item.url | link }}`), `page_url` a source path into the relative URL
of its output (`{{ item.source | page_url }}`), `url` a path from the
site root into a URL relative to the page, keeping URLs as they are
(`{{ theme.logo | url }}`), and `asset(path)` gives
the relative URL of the asset `path` (under `assets/`). For themes with
JavaScript modules, `asset_importmap()` is an import map from each
module's plain URL to its hashed one, so modules import each other by
their plain relative names.

The body's classes and data attributes (`lsd-admonition`, `lsd-code`, ...)
are listed in the [HTML markup reference](../reference/html-markup.md).

## render-latex

Writes the whole project as one book in LaTeX, for XeLaTeX and LuaLaTeX:
`lsdocs build --format latex`. See [A book in LaTeX](../guide/latex.md), which
also has what the settings are for.

| Setting | Default | Meaning |
|---|---|---|
| `title` | the site's | The title of the book. |
| `author` | none | Its author, on the title page. |
| `file` | from the title | The name of the main file, without `.tex`; `book` if the title has letters that are not ASCII. |
| `paper` | `"a4"` | `a4`, `a5`, `b5`, `letter`, `legal` or `executive`. |
| `contents_depth` | `3` | How many levels the table of contents has, up to 6; `1` is the chapters alone. |
| `numbering` | `true` | Whether chapters and sections have numbers. |
| `preamble` | none | A file of your own LaTeX, relative to the project directory. |
| `warn_raw` | `true` | Whether raw HTML, which a book cannot show, is a warning. |

It reads `nav-tree` ([transform-nav](#transform-nav) writes it) for the order
of the book.

## versions

Builds each version of the docs into its own folder of the output
folder, and keeps `versions.json` (mike's format), a folder of redirect
pages per alias (`latest/`) and, for the default version, a root
`index.html` beside the version folders. `lsdocs init` does not add it;
build with `lsdocs build version VERSION` (see
[Versioned docs](../guide/versions.md)).

| Setting | Default | Meaning |
|---|---|---|
| `aliases` | `[]` | Names that point at the version, each a folder of redirect pages. |
| `default` | `false` | The site root redirects to this version. |
| `title` | the version | The version's label in version pickers. |

`lsdocs build version`'s `--alias`, `--default` and `--title` replace
these settings. The version is `[project] version`; a build without one
is an error.

Writes the `versions` collection: one entry `{version, title, aliases,
list, versions}`, `list` being the URL of `versions.json` relative to the
version's folder and `versions` the list after this build
([render-html](#render-html) reads it).
