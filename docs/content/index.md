---
title: lsdocs
---

# lsdocs

lsdocs builds documentation sites from Markdown and reStructuredText. Every
step of a build is a **plugin**: parsers turn source files into document
trees, hooks rewrite the trees and share what they gather, and renderers
write the output. The
first-party plugins cover a typical site; your own can be written in Rust,
Python, JavaScript, or any language that can read and write MessagePack.

- [Getting started](guide/getting-started.md): install lsdocs, create a
  site, build and serve it.
- [Configuration](guide/configuration.md): everything `lsdocs.toml`
  accepts.
- [Writing pages](guide/writing.md): what Markdown and reStructuredText
  give you.
- [Generating API pages](guide/api-pages.md): a page for each module or
  class of your source, without writing them.
- [Output formats](guide/formats.md): build something other than a website,
  or several formats at once.
- [A book in LaTeX](guide/latex.md): one document of the whole project, for
  a PDF.
- [Themes](guide/themes.md): choose and set up the look of the HTML
  output.
- [Built-in plugins](plugins/index.md): the plugins that ship with lsdocs
  and their settings.
- [Writing plugins](authoring/index.md): how a build works and how to add
  to it, with guides for [Rust](authoring/rust.md),
  [Python](authoring/python.md), [JavaScript](authoring/node.md) and
  [other languages](authoring/other-languages.md).
- Reference: the [document tree](reference/document-tree.md), the
  [protocol](reference/protocol.md) and the [HTML markup](reference/html-markup.md)
  themes style.

## How a build works

1. lsdocs finds the files under the source directory.
2. It starts the configured plugins, in-process (built-in ones) or as
   child processes (yours), and asks each what it can do.
3. Each source file is **parsed** by the first parser that takes its
   extension. Other files are copied to the output as they are.
4. lsdocs gives sections and headings ids and resolves links between
   documents.
5. The plugins' **hooks** run, each when what it reads is ready: per
   document or once for the project, changing documents or adding entries
   to the **collections** plugins share (cross-reference targets, a
   navigation tree, ...).
6. The **renderer** writes each document; then hooks write site-wide
   files such as a sitemap or an inventory.

A build of several [formats](guide/formats.md) does steps 5 and 6 for each.

Because every parser produces the same tree, hooks and renderers
work with every source format.
