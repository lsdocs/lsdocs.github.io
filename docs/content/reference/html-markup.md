---
title: HTML markup
nav_order: 4
---

# HTML markup

`render-html` writes a document's body as HTML whose classes and data
attributes are a contract with themes, so a theme's stylesheet and
scripts can rely on them. Classes and custom elements it adds are prefixed
`lsd-`. Its `data-` attributes (`data-kind`, `data-label`,
`data-language`, `data-lines`, ...) are not prefixed. Code blocks keep
the `language-*` class, and the `highlight` and `hl-*` classes come from
the `transform-highlight` plugin, also unprefixed. Standard attributes
(`id`, `href`, `role`, `aria-label`) are used as HTML defines them. Plain
elements (paragraphs, lists, block quotes, links, emphasis, inline code,
`hr`, `br`, `img`) carry no class.

This page lists what each node kind becomes. The pages' template
(`page.html`, see [built-in plugins](../plugins/index.md)) wraps the
body, which is the template's `content`.

## Structure

| Node | Markup |
|---|---|
| section | `<section id="...">` around its children. |
| heading | `<h1>` to `<h6>`, with its `id`. With the `heading_anchors` setting (on by default) it ends with ` <a class="lsd-anchor" href="#id" aria-label="Link to this section">#</a>`. A section's title links to the section's id. |
| paragraph, list, list item, block quote, thematic break | `p`, `ul`/`ol` (with `start`), `li`, `blockquote`, `hr`. A task list item starts with a disabled `<input type="checkbox">`. |
| definition list | `<dl class="lsd-definition-list">` with `dt` and `dd`. |
| table | `<div class="lsd-table"><table>...</table></div>`. The wrapper is what scrolls. Cells are `th` (header rows, and `<th scope="row">` for header cells elsewhere) or `td`, with `colspan` and `rowspan`; alignment is a `style="text-align: ..."` on the cell, by the column the cell starts in. |
| figure | `<figure class="lsd-figure" id="...">` with its image and a `<figcaption>`. Its `width` is a `style`, its `align` a class `lsd-align-left`, `-center` or `-right`. |
| image | `<img src="..." alt="...">`, with `title`, its `width` and `height` as a `style`, and its `align` as a class `lsd-align-{left,center,right,top,middle,bottom}`. |
| subscript, superscript | `sub`, `sup`. |

## Code

A code block is a `figure` around the `pre`, inside a `<lsd-copy>`
element (which a script can turn into a block with a copy button):

```html
<lsd-copy><figure class="lsd-code" id="ex" data-language="python"
    data-linenos data-line-start="5" data-lines="1,3-4"><figcaption
    class="lsd-code-title">Caption</figcaption><pre><code
    class="language-python">...</code></pre></figure></lsd-copy>
```

| Part | Meaning |
|---|---|
| `class="lsd-code"` | Every code block. |
| `data-language` | The language, if there is one. |
| `data-linenos` | Present when line numbers were asked for (`linenos`, or MkDocs' `linenums=N`). `data-line-start` is the first line's number, if it is not 1. |
| `data-lines` | The highlighted (emphasized) lines, as written: `1,3-4` (from `emphasize-lines`, or MkDocs' `hl_lines="1 3-4"` with commas for spaces). |
| `id` | The figure's name (`:name:` of `code-block`). |
| `figcaption.lsd-code-title` | The title bar, before the `pre`, when the block has a caption (`:caption:`) or a title (`title="..."` in a fence's info string, as in MkDocs). It holds whichever one there is; with both, the title in `<strong>` and the caption in a `<p>` under it: `<figcaption class="lsd-code-title"><strong>a.py</strong><p>Caption</p></figcaption>`. |

Values in a fence's info string may be quoted (`title="my file.py"`) to
hold spaces.

The default theme's script draws the line numbers and highlighted lines
from these attributes: it adds an `aria-hidden` `<span
class="lsd-linenos">` gutter before the `pre`, and paints the
highlighted lines as a background gradient set in the figure's
`--lsd-code-lines` property. Neither is part of `render-html`'s output.

[Links in code](document-tree.md#links-in-code) are `a` elements in the
`code`, highlighted or not.

When `transform-highlight` knew the language, the `pre` is `<pre
class="highlight"><code class="language-rust">...</code></pre>`, with
its tokens in `<span class="hl-...">`s (the default theme colors them): a
class for each part of a token's scope, so `storage.type.rust` is
`hl-storage hl-type hl-rust`.

## Admonitions

```html
<div class="lsd-admonition" data-kind="warning">
<p class="lsd-admonition-title">Warning</p>
...
</div>
```

`data-kind` is the admonition's kind: `note`, `warning`, `tip` and the
others the parsers make, and Sphinx's `versionadded`, `deprecated`,
`seealso` and `todo`, or a site's own. The title is its own, or made from the
kind ("Reading list" for `reading-list`).

One that folds is a `details`, with `open` if it starts so:

```html
<details class="lsd-admonition" data-kind="note" open>
<summary class="lsd-admonition-title">Note</summary>
...
</details>
```

The `extras` plugin sets a kind's color and icon as `--lsd-kind` and
`--lsd-kind-icon` (an image, for `mask`) on
`.lsd-admonition[data-kind="..."]`. Set defaults for them there and use them
in the theme's stylesheet.

## Icons

The role `ii` (the `extras` plugin) becomes an empty element with the CSS
variable that holds the icon's SVG, and the icon's width over its height:

```html
<span class="lsd-ii" style="--lsd-ii: var(--lsd-ii-material-library); --lsd-ii-ratio: 1" aria-hidden="true"></span>
```

With a title it has `role="img" aria-label="..." title="..."` in place of
`aria-hidden`. A theme draws it, as a mask over the text's color, say:

```css
.lsd-ii {
  display: inline-block;
  height: 1em;
  width: calc(1em * var(--lsd-ii-ratio));
  background: currentColor;
  mask: var(--lsd-ii) center / contain no-repeat;
}
```

## Tabs

`tab-set` and `tab-item` directives (the `extras` plugin, which draws this
and the buttons and icons below, unless a theme
[draws them itself](../guide/themes.md#drawing-nodes)) become a custom
element with one panel per tab:

```html
<lsd-tabs class="lsd-tabs">
<div class="lsd-tab" data-label="Rust" role="group" aria-label="Rust">
...
</div>
</lsd-tabs>
```

Without a script the panels are plain blocks, one after the other (the
default theme shows each `data-label` above its panel). A script builds
the tab buttons from the `data-label`s and shows one panel at a time.

## Buttons

`button-link` and `button-ref` directives (the `extras` plugin) become a
paragraph holding a link drawn as a button:

```html
<p class="lsd-button-row" data-align="center">
<a class="lsd-button" href="guide/setup.html" title="..." data-color="primary" data-outline data-expand>...</a>
</p>
```

`data-align` (`left`, `center` or `right`), `data-color` (sphinx-design's
color names, such as `primary` or `danger`), `data-outline` and
`data-expand` are there only when the directive sets them; `title` is its
`tooltip`. The link's `href` is resolved like any other link's.

## API items

An item of the API documentation (a function, a class, ...) is its
signature, then everything about it, the items in it included:

```html
<div class="lsd-api-item" id="cpp.geo.Point" data-kind="struct" data-scope="geo::Point">
<div class="lsd-api-signature"><pre class="highlight"><code
    class="language-cpp">struct <span class="lsd-api-name">Point</span></code></pre>
<a class="lsd-anchor" href="#cpp.geo.Point" aria-label="Link to this item">#</a></div>
<div class="lsd-api-body">
<p>A point in the plane.</p>
<div class="lsd-api-item" ...>...</div>
</div>
</div>
```

| Markup | Meaning |
|---|---|
| `id` | Where links to the item lead. An item shown more than once has it in one place only. |
| `data-kind` | The item's kind: `function`, `class`, ... |
| `data-scope` | The item's qualified name, as its language writes it. |
| `.lsd-api-signature` | One signature, or several that share the documentation below. Overloads documented one by one are more of these in the same item, each with its own `.lsd-api-body`. |
| `.lsd-api-name` | The item's own name in the signature, in several elements if something else is inside it. |
| `.lsd-anchor` | A link to the item itself, after its first signature. Not there without an `id`, or with `heading_anchors = false`. |
| `.lsd-api-body` | The documentation, then the items inside this one. Not there if there is nothing below the signature. |
| `.lsd-api-field` | A titled part of the documentation, its title in the first `p`. `data-name` says which: `parameters`, `type-parameters`, `returns`, `return-values`, `yields`, `raises`, `attributes`, `examples`, `see-also`, or `section` for one with a title of its own. |

A signature is not a `figure.lsd-code` and has no copy button. The types
in it are [links](#code).

## Footnotes

A reference is `<sup class="lsd-footnote-ref"><a href="#fn-1"
id="fnref-1">1</a></sup>`. Consecutive definitions share one block:

```html
<div class="lsd-footnotes" role="doc-endnotes">
<div class="lsd-footnote" id="fn-1">
<p class="lsd-footnote-label"><a href="#fnref-1">1</a></p>
...
</div>
</div>
```

## Math

A formula is MathML, with its LaTeX as an annotation that browsers do not
show. One on its own line has `lsd-math-display` instead of `lsd-math-inline`,
and the text of its `\tag`, if it has one, after the formula:

```html
<span class="lsd-math lsd-math-display"><math display="block"><semantics>
  <msup><mi>x</mi><mn>2</mn></msup>
  <annotation encoding="application/x-tex">x^2 \tag{1}</annotation>
</semantics></math><span class="lsd-math-number">(1)</span></span>
```

A formula that could not be converted is a `<code class="lsd-math-source">`
with its LaTeX in the `span`. With `math = "source"`, the `span` has `\(...\)`, or `\[...\]` on its
own line, for a script.

## Other custom nodes

A `custom` node (a node kind a plugin makes up, such as `toc`,
`backlinks`, `centered` or `hlist`) is a `<div class="lsd-KIND">` around
its children, so the table of contents is `lsd-toc` and the list of
backlinks `lsd-backlinks`. With `html_tag` set, the element is that one
(a `p`, `h2`, `section`, `aside` or `nav`); with an `id` attribute it has
that id. An inline custom node (attribute `inline: true`) is a `span`, or
its `html_tag` (`em`, `kbd`, `abbr`, `cite`, ...), with the same class scheme
(`lsd-abbreviation`, ...), the strings in its `classes`
attribute as further classes, and its `title`.

A directive no plugin handled and its parser did not parse (an unknown
one, which lsdocs also reports with an `unhandled-directive` warning) is
a `<div class="lsd-directive" data-name="NAME">` holding a warning
admonition, then any children:

```html
<div class="lsd-directive" data-name="NAME">
<div class="lsd-admonition" data-kind="warning">
<p class="lsd-admonition-title">Unknown directive "NAME"</p>
<lsd-copy><figure class="lsd-code" data-language="json">
<figcaption class="lsd-code-title">argument</figcaption>...</figure></lsd-copy>
<lsd-copy><figure class="lsd-code" data-language="json">
<figcaption class="lsd-code-title">options</figcaption>...</figure></lsd-copy>
<lsd-copy><figure class="lsd-code">
<figcaption class="lsd-code-title">content</figcaption>...</figure></lsd-copy>
</div>
</div>
```

The code blocks hold the directive's `argument` and `options` as JSON
(each only when set) and its `content` as written. A role no plugin
handled is its text.

Raw HTML nodes are written as they are.
