---
nav_order: 3
---

# Writing pages

Pages are Markdown (`.md`, `.markdown`) or reStructuredText (`.rst`) files
under the source directory. Both produce the same document tree, so links,
tables of contents and the navigation work the same way in either. See
[reStructuredText](restructuredtext.rst) for what is particular to it.

Any other file there is copied to the output as it is. Two files cannot
have one address: `setup.md` beside `setup.rst`, or beside a file
`setup.html`, is an error that names both. Rename or move one of them.

## Markdown

Markdown is CommonMark with the common extensions:

- tables, task lists (`- [x] done`) and strikethrough;
- footnotes (`text[^1]` and `[^1]: the note`);
- definition lists (a term, then `: definition`);
- [formulas](#formulas): `$x^2$` inline and `$$x^2$$` on its own line;
- alerts, which become admonitions:

  ```md
  > [!NOTE]
  > Notes, tips, warnings and the like.
  ```

  (see [Admonitions](#admonitions) for those with a title, or that fold);

- explicit heading ids: `## Install {#setup}`.

Raw HTML is passed through to the HTML output.

## Directives and roles

Directives and roles from plugins, such as Sphinx's from `sphinx-addons`,
are written as MyST writes them. A directive is a fenced block whose
language is `{name}`: the rest of the first line is its argument, then
come its options, as `:name: value` lines or YAML between `---` lines,
then its content. In reStructuredText, the same directive is written as
usual:

``````{tab-set}
`````{tab-item} Markdown
````md
```{versionadded} 2.0
:class: important

The *new* option.
```
````
`````
`````{tab-item} reStructuredText
```rst
.. versionadded:: 2.0
   :class: important

   The *new* option.
```
`````
``````

A role is `{name}` right before inline code: `` {kbd}`Ctrl+C` ``,
`` {ref}`the setup <setup>` ``. A plugin says which directives and roles
it handles. A `{name}` fence no plugin handles is reported with a
warning and shown as written (its name, argument, options and content, in
a warning box), and an unknown role stays text and code.

### Tabs

Content in tabs is a `tab-set` directive of `tab-item`s, each with its
label as the argument (the `extras` plugin). Tab sets are linked: choosing a
label in one shows it in every tab set of the page that has it.

```````{tab-set}
``````{tab-item} Markdown
`````md
````{tab-set}
```{tab-item} Rust
Rust's way.
```
```{tab-item} Python
Python's way.
```
````
`````
``````
``````{tab-item} reStructuredText
```rst
.. tab-set::

   .. tab-item:: Rust

      Rust's way.

   .. tab-item:: Python

      Python's way.
```
``````
```````

### Admonitions

An admonition is a directive named as its kind: `attention`, `caution`,
`danger`, `error`, `hint`, `important`, `note`, `tip` or `warning`. The
directive `admonition` takes a title as its argument, and a kind as its
`:class:`. Sphinx's `seealso`, `todo` and notes of versions are the
`sphinx-addons` plugin's, and a site can
[add its own, or change the look of these](../plugins/index.md#admonitions).

With `:collapsible:` the reader can fold an admonition by its title. It
starts open if the option says `open`, and folded if it says anything else
or nothing. (In Sphinx, nothing means open.)

```````{tab-set}
``````{tab-item} Markdown
`````md
```{tip}
:collapsible: open

Press the title to fold this.
```

```{admonition} For the curious
:class: note
:collapsible: closed

This starts folded.
```
`````
``````
``````{tab-item} reStructuredText
```rst
.. tip::
   :collapsible: open

   Press the title to fold this.

.. admonition:: For the curious
   :class: note
   :collapsible: closed

   This starts folded.
```
``````
```````

They look like this:

```{tip}
:collapsible: open

Press the title to fold this.
```

```{admonition} For the curious
:class: note
:collapsible: closed

This starts folded.
```

Folding needs no JavaScript. A link to something in a folded admonition opens
it, and all are open in print.

### Icons

The role `ii` (the `extras` plugin) is an icon in a line of text, in its
color and size: {ii}`material/library` {ii}`octicons/git-branch-16`
{ii}`fontawesome/solid/star` {ii}`simple/rust`. Its text is the name of the
icon: the pack, a slash, and the icon's name in the pack.

```````{tab-set}
``````{tab-item} Markdown
```md
{ii}`material/library` Further reading, {ii}`written in Rust <simple/rust>`
and {ii}`images/logo.svg`.
```
``````
``````{tab-item} reStructuredText
```rst
:ii:`material/library` Further reading, :ii:`written in Rust <simple/rust>`
and :ii:`images/logo.svg`.
```
``````
```````

- Screen readers pass over an icon, which is right if the text beside it says
  the same. Where the icon stands alone, give it a title, with the name
  in `<...>`: it is read out, and shown on hover.
- A name that ends in `.svg` is a file of yours, relative to the directory
  of `lsdocs.toml`. It is drawn in one color, so an image in several is
  better an image.
- An icon that does not exist is a warning.
- The id of a heading has the names of its icons in it
  (`material-library-further-reading`). Give the heading an id or a label of
  its own to keep links short.

[The packs](../plugins/index.md#icons) says where to look names up, and which
licenses the icons have.

### Buttons

A button is a `button-link` directive (to a URL or a page's path) or a
`button-ref` (to a page by its name, with or without its extension, or
to a label), with its text as the content (the `extras` plugin, with
sphinx-design's names). Without text, a `button-link` shows its URL and a
`button-ref` the title of what it points to. `color` (`primary`,
`secondary`, `success`, `info`, `warning`, `danger`, `muted`, `light`,
`dark`, `white` or `black`) fills it, `outline` keeps it outlined,
`align` (`left`, `center` or `right`) places it, `expand` makes it as
wide as the page, and `tooltip` is shown on hover.

```````{tab-set}
``````{tab-item} Markdown
`````md
```{button-link} https://github.com/lsdocs
:color: primary
Get the code
```

```{button-ref} guide/setup
:align: center
```
`````
``````
``````{tab-item} reStructuredText
```rst
.. button-link:: https://github.com/lsdocs
   :color: primary

   Get the code

.. button-ref:: guide/setup
   :align: center
```
``````
```````

## Formulas

A formula is written in LaTeX. The build turns it into MathML, which browsers
draw by themselves, without a script:

```````{tab-set}
``````{tab-item} Markdown
```md
The area of a circle is $\pi r^2$, and

$$\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$$
```
``````
``````{tab-item} reStructuredText
```rst
The area of a circle is :math:`\pi r^2`, and

.. math::

   \int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}
```
``````
```````

The area of a circle is $\pi r^2$, and

$$\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$$

Understood are most symbols of LaTeX and `amssymb`, fractions, roots, accents,
arrows, colors, text, the alphabets such as `\mathbb`, and the environments
`matrix` and its kinds, `array`, `cases`, `align`, `gather` and the like. Lines
need no environment: `a &= b \\ &= c` is enough. The `\tag{1}` of a formula on
its own line is shown at the right.

What you write often can be a macro. One that is defined in a formula, with
`\newcommand`, `\def` or `\DeclareMathOperator`, is for that formula. Those for
every page are in the settings:

```toml
# .config/lsdocs/html/settings.toml
[math_macros]
"\\R" = "\\mathbb{R}"
"\\norm" = "\\left\\| #1 \\right\\|"   # \norm{x}
```

A formula with a mistake, or with a command that lsdocs does not know, is a
warning, and the page shows its LaTeX:

```text
warning[math]: guide/model.md:12:1: formula not typeset: unknown command `\ce`
```

Chemistry (`\ce`), units (`\SI`, `\qty`) and TeX's own programming (`\if`,
`\let`) are not understood. For a site that needs them, `math = "source"` at
the top of that settings file leaves every formula as it is for
[MathJax](https://www.mathjax.org) or [KaTeX](https://katex.org), which you
load from a [template of yours](themes.md#overrides).

The font of formulas is [a setting of the theme](themes.md#fonts). A
[LaTeX book](latex.md) has the formulas as you wrote them, without these
macros: define them in its preamble as well.

## Front matter

A Markdown page may start with YAML between `---` lines (or TOML between
`+++` lines). In reStructuredText, a field list at the very top of the
page does the same (`:title: Custom title`). Keys the built-in plugins
read:

| Key | Meaning |
|---|---|
| `title` | The page title, instead of its first heading. |
| `nav_title` | The title in the navigation. |
| `nav_order` | Sort key among the pages of a directory; pages without one come after, by file name. |
| `nav_exclude` | `true` leaves the page out of the navigation. |
| `nav_children` | The pages below this one in the navigation, in order (source paths, relative to the page or, with a leading `/`, to the source directory). On the root `index` page, it makes the navigation follow these lists instead of the directories. An entry can also be a group with a title (see below). |
| `sitemap` | `false` leaves the page out of the sitemap. |

In `nav_children`, a group gives the pages it lists a title of their own in
the navigation, without a page for it. It has a `title` and `children`,
which can hold groups too. For example, on the root `index` page:

```yaml
nav_children:
  - intro.md
  - title: Guide
    children: [guide/install.md, guide/themes.md]
```

A page is listed once, where it is first named. The lists of other pages
are used only if the root `index` page has one.

Every key is available to page templates as `page.metadata`. The host
sets `generated: true` on pages a plugin generates (the general index,
say), which have no source file; the default theme gives them no
edit link.

## Sections and ids

A heading starts a section, which holds everything up to the next heading
of the same or a higher level. Sections get ids from their titles
(`## Getting started` is `getting-started`), unless the page gives one, so
`page.md#getting-started` links to it. Ids are unique within a page:
a second `## Example` is `example-1`.

## Links

Link to other pages by their source path, relative to the page:
`[setup](../guide/getting-started.md#install)`. lsdocs points the link at
the page's output, and reports links to files or anchors that do not exist.
A link without text, such as `[](getting-started.md)`, shows the title of
the page or section it points to.

The navigation follows the source directories: a directory's `index` page
names and links its section of the navigation.
