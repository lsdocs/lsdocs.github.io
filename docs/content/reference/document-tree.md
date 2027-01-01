---
title: Document tree
nav_order: 1
---

# The document tree

A document is a map with its `source` path (relative to the source
directory, with `/`), its `metadata` (front matter) and its `children`.
Nodes are maps with a `type` and that type's fields; every node may have a
`span`, the byte range (`start`, `end` exclusive) of the source it came
from. What a plugin brings in from another file, such as a doc comment, has
its place there: the document lists the file in `sources`, and the `span` has
a `source`, the file's index in that list. The JSON Schema is `schema/doctree/document.json` in the repository.

## Blocks

| Type | Fields | Children |
|---|---|---|
| `section` | `id` | A `heading`, then the section's content and subsections. |
| `heading` | `level` (1 to 6), `id` (only outside a section title) | Inlines. |
| `paragraph` | | Inlines. |
| `list` | `ordered`, `start` | `list_item`s. |
| `list_item` | `checked` (task lists) | Blocks. |
| `block_quote` | | Blocks. |
| `code_block` | `language`, `info`, `value` | None, or inlines with the text of `value`: see [Links in code](#links-in-code). |
| `table` | `align` (per column: `none`, `left`, `center`, `right`) | `table_row`s. |
| `table_row` | `header` | `table_cell`s. |
| `table_cell` | `colspan`, `rowspan` (left out for 1), `header` (a header cell outside a header row, such as a stub column) | Inlines or blocks. |
| `thematic_break` | | |
| `admonition` | `kind` (`note`, `warning`, ...), `title` (left out: the renderer makes one from the kind), `collapsible` (`open` or `closed`, how it starts; left out: it does not fold) | Blocks. |
| `definition_list` | | `definition_term`s, each followed by `definition_description`s. |
| `footnote_definition` | `label` | Blocks. |
| `figure` | `id`, `width` (a CSS length), `align` (`left`, `center`, `right`) | An image (or other content), then an optional `caption`. |
| `math` | `value`, `display` | |
| `raw` | `format` (`html`), `value` | |

## Inlines

| Type | Fields | Children |
|---|---|---|
| `text` | `value` | |
| `emphasis`, `strong`, `subscript`, `superscript` | | Inlines. |
| `inline_code` | `value` | |
| `link` | `url`, `title`, `target` | Inlines (none: the target's title is filled in). |
| `image` | `url`, `alt`, `title`, `width` and `height` (CSS lengths: `200px`, `50%`), `align` (`left`, `center`, `right`, or within the line: `top`, `middle`, `bottom`) | |
| `line_break` | | |
| `footnote_reference` | `label` | |
| `anchor` | `id` | |

`math` and `raw` are also inlines.

## Directives and roles

Parsers make a `directive` node of every directive (`.. name::` in
reStructuredText, a ```` ```{name} ```` fence in Markdown) their format
does not build in, and a `role` node of every role a plugin defines
(`` :name:`text` ``, or `` {name}`text` `` in Markdown):

| Node | Fields |
|---|---|
| `directive` | `name`, `argument`, `options` (name to value), `content` (the raw text), `children` |
| `role` | `name`, `text`, `children` |

For a directive a plugin defines, content that is markup is parsed into
`children`, and an argument that is markup into a first child of kind
`custom:directive_argument`. A hook selects them as `directive:<name>`
and `role:<name>` (`role:<domain>:*` for a domain's roles), and replaces
them with what they mean.

A `directive` or `role` node no plugin handles is replaced by its
children, with a warning (`unhandled-directive`, `unhandled-role`).

## Custom nodes

`custom` nodes have a `kind`, free-form `attrs` and `children`:
plugin-defined content, such as tabs or diagrams, that other plugins turn
into core nodes or render. Hooks select them as `custom:<kind>`.

Renderers draw a `custom` node they don't know as a block holding its
children, or, if its attribute `inline` is `true`, as an inline element
(`render-html` uses a `span`, or the element `html_tag` names, with
`title` as its title and the strings in `classes` as extra classes).
Parsers use this for inline semantics without a core kind, such as
abbreviations (`html_tag: abbr`) and titles of works (`html_tag: cite`).

## Links between documents

A `link` may carry a `target`, saying where it points:

- `document` (a source path) and `anchor`, or just an `anchor` in the same
  document: lsdocs fills these in for links by relative path;
- a `label` to look up among the anchors of every document, which
  `transform-links` resolves;
- or a `url`, outside the site.

Renderers link to the target's output, so the link works whatever the
target's source format.

A cross-reference that names an object (`:py:func:`, `:ref:`, `:doc:`,
...) is a `pending_reference` until something resolves it:

| Field | Means |
|---|---|
| `domain`, `role` | `py` and `func`; `std` for labels, terms and documents. |
| `target` | The name as written, title split off. |
| `scope` | The module or class it was written in, innermost last. |
| `explicit` | Whether the author gave a title; if not, the resolver may show the target's. |
| `optional` | Whether it is fine that nothing has the target. |
| `children` | What to show. |

The plugin that handles a role writes the `pending_reference`, and the
plugins that know objects write `link-targets` entries; `transform-links`
matches the two (see [transform-links](../plugins/index.md#transform-links)).
One left unresolved is shown as its text, and reported as
`missing-reference` unless it is `optional`.

### Links in code

A `code_block` whose code has links holds the code twice: as text in
`value`, and in `children` as `text`, `link` and `pending_reference` nodes
whose text together is `value`. The apidoc plugins write a signature this
way, with an optional `pending_reference` for each type it names:

```json
{
  "type": "code_block",
  "language": "python",
  "value": "area(of: Circle)",
  "children": [
    { "type": "text", "value": "area(of: " },
    {
      "type": "link",
      "url": "#py.shapes.Circle",
      "children": [{ "type": "text", "value": "Circle" }]
    },
    { "type": "text", "value": ")" }
  ]
}
```

What needs only the code reads `value`; a plugin that changes `value`
changes or removes `children` too. `render-html` puts the links into the
highlighted code; if the text of `children` is not that of the code, it
shows `children` as they are, without highlighting.

## API items

An item of the API documentation, placed or described by hand, is made of
`custom` nodes that say what its parts are, whatever the output format:

| Kind | Holds | Attributes |
|---|---|---|
| `api-item` | An `object_target`, if links to the item lead here; then one or more `api-signature`, each followed by an `api-body` if there is anything below it. | `name`, the qualified name as the language writes it (`geo::Point`); `scope`, the same as a list; `item_kind`; `domain`; `toc` ([below](#nodes-in-the-table-of-contents)). |
| `api-signature` | One `code_block`: one signature, or several that share the documentation below. | `names`: where the item's own name is in the code, as a list of byte ranges `[start, end]`, the end not included. Missing if it is not there. |
| `api-body` | The documentation; in the last one also a summary and the `api-item` of each member. | |
| `api-field` | A titled part of the documentation: its title, then its content. | `name`: `parameters`, `type-parameters`, `returns`, `return-values`, `yields`, `raises`, `attributes`, `examples`, `see-also`, or `section` for one with a title of its own. |

## Nodes in the table of contents

[transform-toc](../plugins/index.md#transform-toc) lists the sections of a
page, and any `custom` node that asks for it with a `toc` attribute. API
items do; a plugin's own nodes can too:

```json
{
  "type": "custom",
  "kind": "exercise",
  "attrs": {
    "toc": {
      "title": "Fractions",
      "name": "Exercise 3: Fractions",
      "kind": "exercise"
    }
  },
  "children": [
    { "type": "anchor", "id": "exercise-3" },
    { "type": "paragraph", "children": [{ "type": "text", "value": "..." }] }
  ]
}
```

| Key | Means |
|---|---|
| `title` | What the entry shows. |
| `name` | Optional. The full name. The `default` theme shows it when the pointer is on the entry. |
| `kind` | Optional. What the node is. The `default` theme shows a badge with a letter for it. |

The entry leads to the node's first child, which must be an `anchor` or an
`object_target`. Without one, or without a `title`, the node is not listed,
but what is in it is.

## Ids

Parsers set only the ids authors wrote. lsdocs then gives every other
section, and every heading outside a section title, the slug of its title:
lowercase, letters and digits kept, every other run of characters one `-`,
made unique in the document with `-1`, `-2`, ...
