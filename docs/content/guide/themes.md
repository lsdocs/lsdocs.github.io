---
title: Themes
nav_order: 8
---

# Themes

`render-html` writes pages with a **theme**: templates, stylesheets and
scripts, plus a handful of settings. You choose a theme and set it up in
the plugin's settings file, `.config/lsdocs/<name>/settings.toml` (see
[Configuration](configuration.md#plugin-settings); `<name>` is the
instance name in `lsdocs.toml`, `html` here).

## Choosing a theme

```toml
# .config/lsdocs/html/settings.toml
theme = "default"
```

Two themes are built in:

- `default`: the flagship. A header bar, the site navigation on the left
  and the page's table of contents on the right (both in a drawer on
  narrow screens), light and dark color schemes, search, content tabs
  and copy buttons for code. It makes no requests to other sites unless
  its settings add them.
- `plain`: one stylesheet, the site navigation beside the page and the
  table of contents as a drop-down menu. It has no scripts and no
  settings.

Any other value is a **theme directory**, relative to the project directory
(see [Writing a theme](#writing-a-theme)).

### Browser support

The `default` theme uses current CSS and JavaScript, with no fallbacks:
`light-dark()`, relative color syntax, `:has()`, import maps and module
workers. Evergreen browsers of 2024 and later have all of them; older
ones show a plainer page, or none of the theme's components.

Search needs the site served over http or https: a page opened from
`file://` cannot fetch the index or start the search worker. `lsdocs
serve` serves over http.

## The default theme's settings

A theme's settings go in the `theme_settings` table. Each must be one the
theme declares, and of the kind of its default, so a typo, or a string
where a list belongs, is an error.

```toml
# .config/lsdocs/html/settings.toml
theme = "default"

[theme_settings]
scheme = "auto"
primary = "teal"
accent = "deep-orange"
font_text = "fontsource:Inter@6.0.3"
logo = "images/logo.svg"
favicon = "images/favicon.png"
extra_css = ["css/site.css"]
social = [
    { icon = "simple/mastodon", link = "https://example.social/@project" },
    { icon = "mail", link = "mailto:docs@example.com" },
]
footer = "Copyright 2026 Example"
edit_url = "https://example.com/repo/edit/main/docs/{path}"
repo_url = "https://github.com/example/project"
```

| Setting | Default | Meaning |
|---|---|---|
| `scheme` | `"auto"` | The color scheme until the reader picks one with the header's button: `"auto"` (the system's), `"light"` or `"dark"`. |
| `primary` | `"indigo"` | The header's color and the links': a palette name (`red`, `pink`, `purple`, `deep-purple`, `indigo`, `blue`, `light-blue`, `cyan`, `teal`, `green`, `light-green`, `lime`, `yellow`, `amber`, `orange`, `deep-orange`, `brown`, `grey`, `blue-grey`, `black`, `white`), else any CSS color. |
| `accent` | `"indigo"` | The color of hovered links and focus; the same names. |
| `font_text`, `font_code`, `font_math` | `"fontsource:Roboto@6.0.1"`, `"fontsource:Roboto Mono@6.0.1"`, `"fontsource:STIX Two Math@6.0.0"` | The fonts of text, code and formulas: see [Fonts](#fonts). |
| `logo`, `favicon` | `""` | Paths from the site root (files in the source directory are copied to the output), or URLs. |
| `language` | `"en"` | The pages' `lang`, and the language of the theme's labels (English where it has none). |
| `extra_css`, `extra_js` | `[]` | Stylesheets and scripts added to every page: paths from the site root, or URLs. |
| `social` | `[]` | Footer links: `{ icon = "mail", link = "..." }`; `icon` is `link`, `mail`, `rss`, `chat`, `code`, `github`, `gitlab`, `codeberg` or `bitbucket`, an icon of a [pack](../plugins/index.md#icons) (`simple/mastodon`), else an image's path or URL. `title` is what shows on hover and what screen readers say, by default the title of a pack's icon ("Mastodon"), else `icon` as written, so give an image one. |
| `footer` | `""` | The footer's text (HTML). |
| `edit_url` | `""` | An edit-this-page link: a URL with `{path}` for the page's source path. Generated pages, such as the general index, get none. |
| `toc_integrate` | `false` | On wide screens too, the page's table of contents is in the navigation, below the page, instead of in a column on the right. |
| `toc_title_is_page_title` | `false` | The table of contents is titled with the page's title, instead of "On this page". |
| `repo_url` | `""` | A link to the project's repository in the header, next to search. GitHub, GitLab, Codeberg and Bitbucket URLs get their mark, others a generic code icon. |

The theme's stylesheets use cascade layers, so a stylesheet in
`extra_css` overrides them without out-specifying them. Colors, fonts and
sizes are `--lsd-` custom properties (`--lsd-bg`, `--lsd-font-text`, ...)
that it can set, also those that a setting gives a value. One that sets
`--lsd-primary` sets `--lsd-primary-fg` too, the color of text on it:

```css
:root {
  --lsd-primary: #ffd54f;
  --lsd-primary-fg: #000;
}
```

The stylesheet comes after those that plugins add, so a rule of the same
selector overrides theirs, such as `.lsd-admonition[data-kind="note"]`.

### Fonts

The theme comes with Roboto for text and Roboto Mono for code, in every
weight, upright and italic, and STIX Two Math for
[formulas](writing.md#formulas). They are part of your site, so readers fetch
them from nowhere else, and a build needs no network. Three settings choose
others:

```toml
# .config/lsdocs/html/settings.toml
[theme_settings]
font_text = "fontsource:Inter@6.0.3"   # lsdocs downloads it, at this version
font_code = "fonts/company-mono.css"   # your stylesheet, in the project
font_math = "fontsource:Noto Sans Math@6.0.0"
```

| Written | Is | Network |
|---|---|---|
| `fontsource:<family>@<version>` | A font of [Fontsource](https://fontsource.org), which has those of Google Fonts and more | the first build |
| a path that ends in `.css` | A [stylesheet of yours](#a-font-of-your-own), relative to the project directory | none |
| `system` | The fonts of the reader's system | none |
| any other text | The name of a font that the reader has, or that a stylesheet in `extra_css` loads | none |

For characters that a font lacks, the reader's system fonts are used.

A font for formulas must be made for them: it has braces and roots of every
height, which other fonts lack. With `font_math = "system"`, readers see the one
of their system. Windows and macOS have one, phones may not.

#### A font of Fontsource

Write the family as Fontsource shows it, and the version of its package:
"Package release" in the tab "About" of the family's page. Or write
`fontsource:Inter` and run `lsdocs fonts update`, which adds the newest
version. A build without a version is an error: a font changes only when you
change that line.

You get the variable font, with every weight, if the family has one, else its
regular and bold, each with italics where the family has them. A browser
fetches only the files with the characters that a page uses.

The first build downloads the font to `.lsdocs-cache/fonts/`, and later ones
take it from there, with `--no-cache` too. In CI, keep that directory between
runs to download it once. A download that fails is an error. For builds that
never use the network, keep the font in the project:

1. Build once where there is a network.
2. Copy the font's directory out of the cache, for example
   `.lsdocs-cache/fonts/inter@6.0.3/` to `fonts/inter/`.
3. Name its stylesheet: `font_text = "fonts/inter/inter.css"`.

Neither of the two ways below updates such a copy.

#### New versions

`lsdocs fonts` lists the fonts of the site and says which have a newer version:

```console
$ lsdocs fonts
font_text  Inter 6.0.2          6.0.3 is out
font_code  Roboto Mono 6.0.1    shipped with the theme
font_math  STIX Two Math 6.0.0  shipped with the theme
```

`lsdocs fonts update` writes the newest versions into the settings file, and
changes nothing else in it.

With [Renovate](https://docs.renovatebot.com), a preset opens a pull request
for each new version. Add it to the `extends` of your `renovate.json`:

```json
{
  "extends": ["config:recommended", "github>lsdocs/lsdocs//renovate/fonts"]
}
```

Fontsource does not say when a version came out, so Renovate's
`minimumReleaseAge` does not apply to fonts.

The theme's own fonts are updated with lsdocs, unless you write their line in
your settings.

#### A font of your own

Write a stylesheet with an `@font-face` rule for each file of the font, and
name the stylesheet in the setting:

```css
/* fonts/company-mono.css */
@font-face {
  font-family: "Company Mono";
  src: url("company-mono.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}

@font-face {
  font-family: "Company Mono";
  src: url("company-mono-bold.woff2") format("woff2");
  font-weight: 700;
  font-display: swap;
}
```

The files are found relative to the stylesheet, in any format that browsers
read, and are copied to the site. Neither they nor the stylesheet have to be
in the source directory. All rules must be for one family: a second font is a
second stylesheet. An `@import` is an error: write the rules into the
stylesheet itself. A `url(...)` that is a full address, or begins with `/`,
stays as it is, with a warning, and its file is not copied.

#### Licenses

Publishing a site passes its fonts on, so check that the license of a font
allows that. The theme's fonts are under the SIL Open Font License. The
license of a font from Fontsource is in the site beside its files. So is a
file named `LICENSE` beside a stylesheet of yours, unless that is in the
project directory itself, where `LICENSE` is the project's.

### The navigation menu

On a screen too narrow for the navigation beside the page, the header's
menu button opens it. The menu shows one list at a time. It opens at the
list with the current page or, if that has pages below it, at the list of
those:

- A page with pages below it (a directory with an `index` page, say) is a
  link to that page, with a chevron beside it that opens the list of the
  pages below.
- A group without a page of its own (a directory without an `index`, a
  toctree's caption, a [group in `nav_children`](writing.md#front-matter))
  opens its list, wherever its row is pressed.
- The arrow at the top of a list goes back to the one above.

On phones the page's table of contents is in the menu too: the list
button beside the current page, or in the bar above the list of the pages
below it, opens it. In the table of contents, an entry with API items below
it, such as a class with methods, has a chevron that opens the list of them.
On tablets the table of contents stays beside the page, unless
`toc_integrate` is set.

The menu needs no JavaScript. With it, the table of contents opens at the
section being read, and Escape, or a link to a part of the page, closes the
menu.

### Search

The header's search button, or `/` or Ctrl+K, opens a dialog. Results are
sections of pages, those whose titles match first; every word typed must
match the start of a word. Arrow keys move through the results and Enter
opens one. Every page is in the index, generated ones too; a page whose
front matter says `search: false` is left out.

### The version picker

In a versioned build (see [Versioned docs](versions.md)) the header shows
a version picker, after the repository link. It fetches the site's
`versions.json` when the page loads, so a page of an older version lists
the versions built after it; when the list cannot be fetched (a page
opened from `file://`, say) it shows the versions known when the page
was built. Picking a version opens the same page in it, or its home page
when it has no such page.

On ReadTheDocs, a site built without the `versions` plugin gets
ReadTheDocs' versions instead, from its Addons' data: every page
declares the Addons API version it reads (`<meta
name="readthedocs-addons-api-version" content="1">`, inert elsewhere).
With the `versions` plugin, lsdocs' own list wins. The picker shows only
with two versions or more. ReadTheDocs' own version menu is turned off
in its project settings (see [Versioned docs](versions.md#readthedocs)).

### Content tabs

Tabs come from the `tab-set` and `tab-item` directives of the
`extras` plugin. Tab sets whose items have the same labels are
linked: choosing a label in one chooses it in the others, and the choice
is remembered.

### Admonitions

One with [`:collapsible:`](writing.md#admonitions) has a chevron at the end
of its title, and its title folds it. The `plain` theme shows the browser's
own marker. Icons and colors come from the theme, unless the
[settings of `extras`](../plugins/index.md#admonitions) have others.

### Buttons

Buttons come from the `button-link` and `button-ref` directives of the
`extras` plugin. The `default` theme outlines a button in the link color,
or fills it with its `color` (outlined in that color with `outline`); the
`plain` theme outlines it, or fills it in its accent color.

## Overrides

To change a part of a theme without copying it, point `overrides` at a
directory laid out like a theme, with `templates/` and `assets/`:

```toml
theme = "default"
overrides = "overrides"
```

Each file there replaces the theme's file of the same path, or adds a new
one. A template can extend the one it replaces, under the name
`theme/<path>`, and replace a single block. `lsdocs serve` reloads the
theme and overrides when a file in either is edited, added or removed.
This replaces the default theme's footer:

```jinja
{# overrides/templates/page.html #}
{% extends "theme/page.html" %}
{% block footer %}
<footer>Built with lsdocs: {{ site.title }}</footer>
{% endblock %}
```

The blocks a theme offers are in its `templates/`; those of the built-in
themes are under `crates/render-html/themes/` in the
[lsdocs-render-html repository](https://github.com/lsdocs/lsdocs-render-html).
The `default` theme's include `title`, `head`, `scripts`, `header`, `nav`,
`toc`, `content`, `pager` and `footer`. With `toc_integrate`, the block
`nav` has the table of contents, and the theme's own block `toc` is empty: to
change the table of contents, replace `nav`. A block `toc` of your own is
shown as well.

## Writing a theme

A theme is a directory:

```text
my-theme/
  theme.toml
  templates/
    page.html
  assets/
    css/theme.css
    js/theme.js
```

lsdocs compiles nothing in `assets/`. Write CSS and JavaScript there by
hand, or have any tool write them, such as a Sass or TypeScript compiler.

While writing a theme, `lsdocs serve` reloads it (restarting the
plugins) when a file in its directory is edited, added or removed, and
reloads the open pages.

`theme.toml` declares the theme's settings and their defaults under
`[settings]`. There is no separate schema: a setting's kind is its
default's (string, number, boolean, list or table), and a site's value
must be of that kind. A top-level `search = true` asks `render-html` for
a search index.

```toml
# theme.toml
search = false
fonts = ["font_body"]

[settings]
accent = "#06c"
footer = ""
font_body = "system"
```

`fonts` lists the settings that name a font. Put that of the text first:
pages load its main file early. Sites write them in the
[forms above](#fonts), and a template sees the font's name, escaped to stand
between quotes in CSS, or an empty text for `system`:

```jinja
<style>
  body { font-family: {% if theme.font_body %}"{{ theme.font_body }}", {% endif %}sans-serif; }
</style>
```

`render-html` links the font's stylesheet
[where those of plugins go](#stylesheets-of-plugins). A theme can ship fonts of Fontsource: a font in
`assets/fonts/<id>@<version>/`, as it is in `.lsdocs-cache/fonts/`, is not
downloaded, and is in a site only if a setting names it.

`templates/` holds [minijinja](https://docs.rs/minijinja) templates
(Jinja syntax, with `extends`, `block` and `include`). Every page is
rendered with `page.html`. A template sees:

| Name | What |
|---|---|
| `content` | The page body, as HTML. |
| `page.title`, `page.source`, `page.url` | The page's title, source path and output path. |
| `page.root` | The relative path from the page to the site root. |
| `page.metadata` | The page's metadata (front matter, and what plugins added). |
| `page.nav` | The navigation, from `transform-nav`. `page.nav["items"]` is a list of `title`, `source` (link to it with the filter `page_url`), `url` (the relative path of the source file), `current` (it is this page), `open` (it has entries below it, and this page is it or one of them) and `children` (more such entries). A group without a page has no `url` and no `source`. |
| `page.toc` | The page's table of contents, from `transform-toc`: a list of `id`, `title`, `level` and `children`. An API item, or another [node that asks to be listed](../reference/document-tree.md#nodes-in-the-table-of-contents), has no `level`, and may have a `name` (its full name) and a `kind` (`function`, `class`, ...). |
| `page.previous`, `page.next` | The neighboring pages (`title` and `source`). |
| `page.canonical` | The page's absolute URL, when `site.base_url` is absolute (an `index.html` page's ends in its folder). |
| `site.title`, `site.base_url` | From `lsdocs.toml`; in a versioned build, `base_url` ends in the version's folder. |
| `site.version` | In a versioned build: `version`, `title`, `aliases`, `versions` (every version's `version`, `title` and `aliases`) and `list`, the URL of `versions.json` relative to the page. |
| `theme` | The theme's settings: its defaults with the site's values. |
| `lsdocs.version` | The lsdocs version. |
| `search_index` | With `search = true`: the path from the site root of the search index, `_lsdocs/search.json`. |

Filters: `link` (a link in a page, such as a source path ending in `.md`,
to the URL of its output), `page_url` (a document's source path to its
URL relative to the current page) and `url` (a path from the site root to
a URL relative to the current page). The function `asset("css/theme.css")`
gives the URL of a file in `assets/`, relative to the page. Assets are
written to `_lsdocs/` with a hash of their contents in their names, so
they can be cached for good; `asset_importmap()` writes an import map
that maps the theme's JavaScript modules' plain URLs to the hashed ones,
so modules can import their neighbors by plain relative paths. In a
CSS file, relative `url(...)` references to other files of `assets/`
(fonts, images, imported stylesheets), resolved from the CSS file's own
path, are rewritten to the hashed names; absolute URLs, `data:` URIs,
fragments and references to files the theme does not have are left as
they are. A script cannot be rewritten: it gets asset URLs from a
template (`asset()`, for example in a `data-` attribute) or the import
map.

The function `pack_icon("material/library")` gives the SVG of an icon of a
[pack](../plugins/index.md#icons), to stand in the page, hidden from screen
readers; `class="..."` gives it a class. Your stylesheet says its size and
color (`width: 1em; fill: currentColor`). An icon that does not exist is an
error. `{% if name is pack_icon %}` tells a name of one from, say, the path
of an image.

### Drawing nodes

Tabs, buttons and icons are drawn by the plugin they come from (`extras`).
A theme draws such a node its own way with a template
`templates/nodes/<kind>.html`, and so does a site, in its
[overrides](#overrides):

```jinja
{# templates/nodes/button.html #}
<div class="my-button" data-color="{{ attrs.color }}">{{ content }}</div>
```

`<kind>` is that of the `custom` node, without `custom:`: `tab-set`,
`tab-item`, `button`, `icon`, or that of another plugin. The template sees:

| Name | What |
|---|---|
| `attrs` | The node's attributes. The plugin that makes it documents them. |
| `content` | What is in the node, as HTML. |
| `page.source` | The page's source path. |
| `theme`, `lsdocs` | As in `page.html`. |

The filters and functions above work in it too. The plugin is not asked
to draw that kind then.

### Stylesheets of plugins

The comment `<!--lsd-plugin-css-->` in the page's head says where the
stylesheets that plugins add go: after the theme's, and before those of the
site. In a page without it they go at the end of the head.

```jinja
<link rel="stylesheet" href="{{ asset('css/theme.css') }}">
<!--lsd-plugin-css-->
{{ asset_importmap() }}
<script type="module" src="{{ asset('js/theme.js') }}"></script>
```

The body's markup is the same for every theme: sections, admonitions,
code blocks and the rest have classes and `data-` attributes that begin
with `lsd-`. [HTML markup](../reference/html-markup.md) lists them; it is
what a theme's stylesheet is written against.
