---
title: Built-in plugins
nav_order: 2
---

# Built-in plugins

These plugins ship with lsdocs and run inside it. Add one with
`builtin = "<name>"`; `lsdocs init` adds them all, in this order. Each
also ships on its own as an executable (see [Executables](#executables)).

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
| `lsdocs-apidoc-c`, `lsdocs-apidoc-cpp` | `lsdocs-apidoc-clang` | `lsdocs-apidoc-clang` | `@lsdocs/apidoc-clang` |
| `lsdocs-ext-ref` | `lsdocs-ext-ref` | `lsdocs-ext-ref` | `@lsdocs/ext-ref` |
| `lsdocs-ext-links` | `lsdocs-ext-links` | `lsdocs-ext-links` | `@lsdocs/ext-links` |
| `lsdocs-transform-highlight` | `lsdocs-transform-highlight` | `lsdocs-transform-highlight` | `@lsdocs/transform-highlight` |
| `lsdocs-transform-links` | `lsdocs-transform-links` | `lsdocs-transform-links` | `@lsdocs/transform-links` |
| `lsdocs-transform-nav` | `lsdocs-transform-nav` | `lsdocs-transform-nav` | `@lsdocs/transform-nav` |
| `lsdocs-transform-toc` | `lsdocs-transform-toc` | `lsdocs-transform-toc` | `@lsdocs/transform-toc` |
| `lsdocs-render-html` | `lsdocs-render-html` | `lsdocs-render-html` | `@lsdocs/render-html` |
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
`:::{name}` fences, `` {name}`text` `` roles and `(label)=` targets.
Built on markdown-it.

## parser-pulldown-cmark

Parses `.md` and `.markdown` files as the pulldown-cmark library reads
them: the same constructs as parser-myst, without directives, roles or
targets. List one Markdown parser per site.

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
  `versionremoved`, `seealso`, and `todo` / `todolist`.
- **Content:** `only`, `centered`, `hlist`, `glossary`, `sectionauthor`,
  `codeauthor`, `acks`, `rubric` (with `:heading-level:`),
  `tabularcolumns` (ignored) and `math` with `:label:`.
- **Index:** the `index` directive and role add entries (`single`,
  `pair`, `triple`, `see`, `seealso`) to a generated `genindex` page,
  which `` :ref:`genindex` `` links to.
- **Structure:** `toctree`, as a list of links to the pages it names and
  their sections. The pages a page's toctrees name become its children in
  the navigation (`nav_children`, for transform-nav), and `:numbered:`
  numbers their sections (`1.2. Title`).
- **Roles:** `ref`, `doc` (to a page in any format), `numref`, `term`,
  `eq`, `any`, `download`, and the inline roles `abbr`, `command`, `dfn`,
  `file`, `guilabel`, `kbd`, `mailheader`, `makevar`, `manpage`,
  `menuselection`, `mimetype`, `newsgroup`, `program`, `regexp`, `samp`
  and `index`.

| Setting | Default | Meaning |
|---|---|---|
| `file_access` | `true` | Let `literalinclude` read files. A page is transformed again when a file it read changes. |
| `tags` | `[]` | Tags `only` expressions test, besides `html`. |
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

Domains (`py:function` and the like) are not supported yet. Link
shortcuts (Sphinx's `extlinks`) are [ext-links](#ext-links)'.

## extras

Content features lsdocs adds of its own, neither docutils' nor Sphinx's,
in reStructuredText and in Markdown alike. It has no settings.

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

## apidoc-python

Documents Python packages from their source code, without running or
importing them: a page per module (under `api/py`) with each class,
function, method, property, attribute and type alias, its signature and
its docstring. Docstrings are reStructuredText (or Markdown, with
`doc_format = "md"`), with Google, NumPy or Sphinx field list sections.
Names starting with `_` and names a module's `__all__` leaves out are
private and left out.

It also brings the `py` domain, in reStructuredText and Markdown alike:
`.. py:function:: name(args)` (and `py:class`, `py:method`,
`py:attribute`, `py:data`, ...) describes an item by hand, `.. py:auto::
pkg.name` places a generated one in a page, and `` :py:func:`name` ``
(`py:class`, `py:meth`, `py:attr`, `py:mod`, `py:obj`, ...) links to one.
Every item, generated or described by hand, is also a `link-targets`
entry (as in each apidoc plugin), and a reference it cannot resolve is
left to [transform-links](#transform-links): another project's object,
through [ext-ref](#ext-ref), say.

| Setting | Default | Meaning |
|---|---|---|
| `paths` | (required) | Packages (directories) and modules (`.py`, `.pyi`) to document, relative to the project directory. |
| `output` | `"api/py"` | Where the pages go, under the source directory. |
| `private` | `false` | Document private items too. |
| `doc_format` | `"rst"` | The markup of docstrings: the extension of a parser (`rst`, `md`). |
| `doc_style` | `"auto"` | Docstring sections: `auto`, `plain`, `google`, `numpy`, `sphinx`, `tags`. |
| `primary` | `false` | Also take the roles without `py:` (`:func:`), as Sphinx's `primary_domain`. |

The plugin SDK's [Python API](https://lsdocs.github.io/lsdocs-plugin-sdk/) is made by it.

## apidoc-typescript

Documents TypeScript and JavaScript from their source (`.ts`, `.tsx`,
`.d.ts`, `.js`, ...), types as written, without the type checker: what
each module exports (functions, classes, interfaces, type aliases, enums,
constants, namespaces), with TSDoc / JSDoc comments (Markdown, `@param`,
`@returns`, `@throws`, `@example`, `@deprecated`; `{@link Name}` links).
Members marked `private`, `#private` or `@internal` are left out. It
brings the `js` domain (`js:function`, `js:class`, `js:interface`,
`js:type`, ..., `js:auto`; roles `js:func`, `js:class`, `js:type`,
`js:obj`, ...).

| Setting | Default | Meaning |
|---|---|---|
| `paths` | (required) | Files and directories, relative to the project directory; `{ path = "src/index.ts", module = "my-package" }` names a module. |
| `output` | `"api/js"` | Where the pages go. |

It takes the other settings of `apidoc-python` too (`private`,
`doc_format`, `doc_style`, `primary`). This site's
[TypeScript API](https://lsdocs.github.io/lsdocs-plugin-sdk/) is made by it.

## apidoc-rust

Documents Rust crates from rustdoc's JSON output: it runs `cargo rustdoc`
for each crate with a nightly toolchain (the JSON output is unstable, so
the plugin names one that writes the format it reads: install it with
`rustup toolchain install nightly-2026-11-14`) and reads what rustdoc
wrote. Types, paths and re-exports are rustdoc's, so they are exact;
like `cargo doc`, it builds the crate's dependencies and runs its build
scripts and procedural macros.

A page per module (under `api/rs`) has each struct, enum, union, trait,
function, macro, constant, static and type alias, with fields, variants,
inherent methods, the traits a type implements and a trait's
implementors. Doc comments are rustdoc's Markdown: its sections
(`# Examples`, `# Panics`, `# Errors`, `# Safety`, `# Arguments`) are
parts of the item, not sections of the page; intra-doc links
(`` [`Point`] ``) become references to items the plugin documents, in
any of its crates, and links to other crates' rustdoc pages (the
standard library's, or docs.rs); code blocks are Rust, without their
hidden `# ` lines. Items of private modules are documented where they
are re-exported. It brings the `rs` domain (`rs:function`,
`rs:struct`, `rs:trait`, ..., `rs:auto`; roles `rs:fn`, `rs:struct`,
`rs:trait`, `rs:mod`, `rs:obj`, ...).

| Setting | Default | Meaning |
|---|---|---|
| `crates` | (required) | Crates, relative to the project directory: a crate's directory (or `Cargo.toml`), a JSON file rustdoc wrote, or `{ path, package, features, all_features, no_default_features }`. |
| `toolchain` | `"nightly-2026-11-14"` | The toolchain cargo runs with (`cargo +<toolchain>`); `""` for cargo as found. |
| `target_dir` | cargo's | Where cargo builds, relative to the project directory. |
| `output` | `"api/rs"` | Where the pages go. |

It takes the other settings of `apidoc-python` too (`private` passes
`--document-private-items`). The plugin SDK's [Rust API](https://lsdocs.github.io/lsdocs-plugin-sdk/)
is made by it.

## apidoc-c and apidoc-cpp

Document C and C++ from their headers with libclang, which parses them as
a compiler would: types and templates are clang's, nothing is compiled.
libclang (10 or later) is loaded when the plugin runs, so it must be
installed: see [Installing libclang](#installing-libclang).

Each header is a module (a page, under `api/c` or `api/cpp`), with what it
declares itself: namespaces (pages of their own), classes, structs and
unions with their fields, methods and constructors, enums, functions and
templates, variables and constants, typedefs and aliases (a typedef of an
anonymous struct is that struct) and macros. Overloads are one item with
each signature. Private and protected members are left out, as are
`detail` namespaces and comments tagged `@internal`.

Doc comments are Doxygen's (`/** */`, `///`, `//!`, `///<`), in
Markdown: `@param` / `\param`, `@return`, `@throws`, `@tparam`,
`@deprecated`, `@note` and the like become sections, `\code` blocks code,
`\c`, `\p`, `\b` and `\e` markup, and `\ref name` and `#name`
references. A header's `@file` comment documents its page; an override
without a comment shows the overridden method's.

They bring Sphinx's `c` and `cpp` domains: `c:function`, `c:struct`,
`c:member`, `c:macro`, `c:type`, ... and `cpp:class`, `cpp:function`,
`cpp:member`, `cpp:type`, `cpp:enum`, ..., with `auto`; roles `c:func`,
`c:struct`, `c:macro`, ..., `cpp:class`, `cpp:func`, `cpp:member`,
`cpp:any`, ....

| Setting | Default | Meaning |
|---|---|---|
| `paths` | (required) | Headers and directories, relative to the project directory; a directory is also an include directory. `{ path = "include/lib.h", module = "lib" }` names a module. |
| `args` | `[]` | Compiler arguments, after `-x c -std=c17` or `-x c++ -std=c++20`: `["-Ithird_party", "-DLIB_API=", "-std=c++17"]`. |
| `output` | `"api/c"`, `"api/cpp"` | Where the pages go. |

They take the other settings of `apidoc-python` too (`private`,
`doc_format`, `doc_style`, `primary`). lsdocs-apidoc-clang's [C and C++
samples](https://lsdocs.github.io/lsdocs-apidoc-clang/) are made by them.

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

## transform-toc

Writes each page's table of contents as page data: the `toc` metadata, a
list of `{ id, title, level, children }` entries for the page's sections
(nested by heading level), which themes show. A first section with a level
1 heading is the page title and is not an entry. Pages with nothing to
list get no `toc`.

| Setting | Default | Meaning |
|---|---|---|
| `depth` | `3` | The deepest heading level listed. |
| `inline` | `false` | Also insert a list of links to the sections into the page, after its first title (a `toc` node). Themes that show `toc` themselves leave it off. |

## transform-links

Checks links between pages, resolves cross-references, fills in the text
of empty links, and can list the pages linking to each page.

| Setting | Default | Meaning |
|---|---|---|
| `check` | `true` | Report links to missing files and anchors. |
| `backlinks` | `false` | Add a list of the pages linking here to each page. |
| `backlinks_title` | `"Pages linking here"` | The heading of that list. |
| `prefer` | `"local"` | Which wins when a name is both this site's and another project's: `"local"` or `"external"`. |

**Resolving.** Plugins that know objects (sphinx-addons, the apidoc
plugins, ext-ref) write them to the `link-targets` collection; the
plugins that handle roles turn each reference into a `pending_reference`
(see [Links between documents](../reference/document-tree.md#links-between-documents)),
which transform-links resolves. It writes a `std:label` entry for every
anchor itself. Each entry is a record:

| Field | Shape | Meaning |
|---|---|---|
| `domain` | `string` | `py`, `cpp`, ..., or `std` for labels, terms and documents. |
| `kind` | `string` | The object type: `function`, `class`, `label`, `doc`, ... |
| `name` | `string` | The name references use (`os.path.join`, a label). |
| `target` | `target` | A document and anchor of this site, or an external `url`. |
| `title` | optional `inline` | What an untitled reference shows. |
| `priority` | optional `integer` | Lower wins among matches (missing is `0`). |

A reference matches an entry of its domain (any domain for `any`) whose
kind its role takes, as Sphinx's tables say (`py:meth` takes `method`,
`classmethod` and `staticmethod`; `ref` takes `label`), and whose name is
the target in each enclosing scope, innermost first, then the bare
target. Among matches, this site's entries win (see `prefer`), then the
lowest `priority`, then the first written. A plugin of your own adds
targets by writing entries of this shape to `link-targets`.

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
`link-targets`, with its URL, priority and display name, and
[transform-links](#transform-links) resolves them, so it needs
transform-links configured. `` :py:func:`~pkg.mod.f` `` shows `f()`, and
an untitled `` :ref:`label` `` shows the label's title from the
inventory.

**Order.** This site's objects win over an inventory's (transform-links'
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
directories.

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
| `theme_settings` | none | The theme's settings: `theme_settings = { footer = "..." }`. Each must be one the theme declares, of the kind of its default. |
| `overrides` | none | A directory, relative to the project directory, whose `templates/` and `assets/` replace or add to the theme's, file by file. |
| `heading_anchors` | `true` | Add a `#` link to each heading with an id. |
| `sitemap` | `true` | Write `sitemap.xml`. |

It reads the `versions` collection, written by the [versions](#versions)
plugin in a versioned build, for templates' `site.version` and the
`default` theme's version picker; pages get a canonical link when the
site's `base_url` is absolute.

Other plugins add stylesheets and scripts to every page through the
`html-assets` collection: entries `{path: output-path, kind: "css" | "js"}`,
which every page links in entry order, just before `</head>`, a `css` as
`<link rel="stylesheet">`, a `js` as `<script defer>`. The plugin that
writes an entry writes its file too, to the `files` collection.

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
| `font_text`, `font_code` | `""` | Font family names for text and code; empty: the system's fonts. Nothing is downloaded: load a web font with `extra_css`. |
| `logo`, `favicon` | `""` | The header's logo and the favicon: paths from the site root (files in the source directory are copied to the output), or URLs. |
| `language` | `"en"` | The pages' `lang`, and of the theme's labels (English where it has none). |
| `extra_css`, `extra_js` | `[]` | Stylesheets and scripts added to every page: paths from the site root, or URLs. |
| `social` | `[]` | Links in the footer: `{ icon = "mail", link = "mailto:..." }`; `icon` is `link`, `mail`, `rss`, `chat` or `code`, else an image's path or URL. |
| `footer` | `""` | The footer's text (HTML). |
| `edit_url` | `""` | An edit-this-page link: a URL with `{path}` for the page's source path, `"https://example.com/repo/edit/main/docs/{path}"`. Generated pages (`generated` metadata) get none. |
| `repo_url` | `""` | A link to the project's repository in the header, with the GitHub, GitLab, Codeberg or Bitbucket mark by host, else a generic code icon. |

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
declares the theme's settings with their defaults (and `search = true`
asks for a search index), `templates/`
([minijinja](https://docs.rs/minijinja) templates; each page is rendered
with `page.html`) and `assets/` (stylesheets, scripts and images, written
to `_lsdocs/` with a hash of their contents in their names). A template
in `overrides` can extend the one it replaces, as `theme/<path>`, and
replace one block:

```jinja
{% extends "theme/page.html" %}
{% block footer %}<footer>Our footer</footer>{% endblock %}
```

The default theme needs a 2024-era evergreen browser (CSS nesting,
`light-dark()`, relative color syntax, `:has()`, import maps and module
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
