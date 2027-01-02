---
title: A book in LaTeX
nav_order: 7
---

# A book in LaTeX

The `render-latex` plugin writes a project as one book, which TeX makes a PDF
of. Add it to `lsdocs.toml`, beside `render-html` or without it:

```toml
[[plugins]]
name = "latex"
builtin = "render-latex"
```

Build it, then compile it with XeLaTeX or LuaLaTeX (pdfLaTeX cannot read it):

```sh
lsdocs build --format latex
cd site-latex
latexmk -xelatex My-docs.tex
```

The main file is named after the title, or `book.tex` if that has letters that
are not ASCII; the setting `file` gives it another name. Beside it are
`lsdocs.sty`, which says how everything looks, the text of the pages in
`pages/`, and the images in `images/`.

## What you need

[TinyTeX](https://yihui.org/tinytex/) or a current TeX Live. A full TeX
Live has every package; TinyTeX gets those it lacks with:

```sh
tlmgr install latexmk xetex luahbtex lm lm-math fontspec unicode-math lualatex-math luaotfload geometry hyperref bookmark booktabs enumitem tcolorbox tikzfill pdfcol dejavu
```

## The order of the book

The book follows the [navigation](../plugins/index.md#transform-nav), toctrees
included:

- A group with a title, such as a `toctree` with a caption, is a part.
- A page is a chapter, and the pages below it in the navigation are its
  sections. The headings of a page go on from there.
- The home page is the introduction, which has no number.
- A page that is not in the navigation comes last, with a warning. One with
  `nav_exclude` in its front matter comes last without.

A link to another page leads to its place in the book.

## Settings

They are in `.config/lsdocs/latex/settings.toml`
([all of them](../plugins/index.md#render-latex)):

```toml
title = "The shapes manual"
author = "The shapes team"
paper = "letter"
preamble = "book.tex"
```

## Fonts and looks

`preamble` names a file of LaTeX that goes before the start of the book. Set
fonts there, load packages, or change a command of `lsdocs.sty`:

```latex
\setmainfont{Libertinus Serif}
\definecolor{lsdlink}{HTML}{8A1C1C}
\geometry{margin=30mm}
```

The font of the book, Latin Modern, has Latin letters only. Other characters
come from DejaVu Sans Mono, which has Greek, Cyrillic and many symbols, if the
package `dejavu` is installed. Name another font for them, such as one with
Chinese:

```latex
\lsdocsfallback{Noto Sans CJK SC}
```

A character that neither font has is printed as its number, like `[U+2705]`,
and TeX's log has a warning. For a book in another script, set the main font:
letters that join, as those of Arabic do, need it, with the name of the
script (`\setmainfont{Amiri}[Script=Arabic]`). Text from right to left is not
laid out so yet.

## What a book cannot show

- **Raw HTML** is left out, with a warning. Give the book its own version with
  [`only`](formats.md#content-for-one-format), or turn the warning off with
  `warn_raw = false`.
- **Images** are PNG, JPEG, PDF or SVG files of the project; an SVG is drawn as
  a PNG. For any other image the alternative text is shown, with a warning.
- **Formulas** go to TeX as they are written. A macro of the setting
  [`math_macros`](writing.md#formulas), or a command that only KaTeX or MathJax
  knows, stops the compilation with an error unless `preamble` defines it. So
  does `\DeclareMathOperator` within a formula, which TeX takes only in
  `preamble`.
- **A cell of a table** that is taller than the paper does not go on to the
  next page.
- **Tabs** come one after another, each below its label, and an admonition that
  folds is open.

Raw LaTeX (`raw:: latex` in reStructuredText) is in the book and in no other
format.
