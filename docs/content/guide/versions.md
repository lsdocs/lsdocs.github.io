---
title: Versioned docs
nav_order: 7
---

# Versioned docs

The `versions` plugin builds each version of your docs into its own
folder of one output folder, as mkdocs' mike plugin does:

```text
site/
  versions.json     every version built here, in the order first built
  index.html        redirects to the default version
  latest/           redirect pages, one per page, into 2.1/
  2.1/              the site, as built for 2.1
  2.0/              the site, as built for 2.0
```

`versions.json` is in mike's format, so tools and themes that read
mike's list read it too. The `default` theme shows a version picker
built from it (see [Themes](themes.md#the-version-picker)).

The plugin does not read git: each build builds whatever is checked out
into the folder of the version you name. Building the versions of a
project's history is a matter of checking each one out and building it,
by hand or in CI (see [Publishing with GitHub Actions](#publishing-with-github-actions)).

## Setting up

Add the plugin to `lsdocs.toml`; it is not one `lsdocs init` adds.

```toml
[[plugins]]
name = "versions"
builtin = "versions"
```

Then build a version:

```sh
lsdocs build version 2.1 --alias latest --default
```

`lsdocs build version VERSION` sets `[project] version` to `VERSION` and
asks the project's plugins to build that version; the `versions` plugin
answers by writing the build to `site/2.1/`. Building `2.0` afterwards
adds `site/2.0/` and lists it in `versions.json`; `site/2.1/` is left as
it is. `build`'s options (`-c`, `--output-dir`, `--base-url`,
`--no-cache`, `-W`) go on either side of `version`.

| Option | Meaning |
|---|---|
| `--alias NAME` | A name that points at this version, such as `latest` or `stable` (repeatable). Each gets a folder of redirect pages into the version, and moves off any other version that had it. A rebuild keeps the aliases the version has; taking one away is a hand edit to `versions.json`. |
| `--default` | The site root (`site/index.html`) redirects to this version. A rebuild of the default version keeps it the default. |
| `--title TEXT` | The version's label in version pickers (default: the version). |

The same settings can live in `.config/lsdocs/versions/settings.toml`
for a plain `lsdocs build` with `[project] version` (or
`LSDOCS_VERSION`) set; an option given on the command line replaces the
setting:

```toml
# .config/lsdocs/versions/settings.toml
aliases = ["latest"]
default = true
title = "2.1 (stable)"
```

The version and each alias must be one folder name: not empty, `.` or
`..`, and without `/`, `\` or `:`. An alias may not be the name of
another version, nor a version the name of another version's alias, and
a version's folder may not be a symlink (mike's way of making an
alias): each is an error before anything is written. With the plugin configured, a build without a version
is an error, and so is `lsdocs build version` without a plugin that
builds versions.

`lsdocs build version` names no plugin: any plugin that declares the
version as its output folder can stand in for `versions`, under any
name. The [protocol](../reference/protocol.md#output-prefixes) says how.

## What gets written

- **The version's folder**, `2.1/`: the whole site, built with the
  version's folder as its root. With `[site] base_url` set, links,
  canonical URLs and the sitemap use `<base_url>/2.1/`.
- **`versions.json`**: a new version goes first; a rebuilt version keeps
  its place, so the order is the order versions were first built. Extra
  fields in the file (mike's `properties`) are kept. The file is read at
  the start of each build: a file that is not a list of versions stops
  the build and is left as it is.
- **An alias folder per alias**, `latest/`: a redirect page for each HTML
  page, into the same page of the version. A version keeps its aliases
  when rebuilt without `--alias`. The folder is replaced on every build
  that has the alias (a symlink there, mike's way of making
  aliases, is removed, never followed). Pages that are not HTML, such as
  a PDF build's, get no alias page.
- **`index.html`** with `--default`: a redirect to the version. A
  rebuild of that version keeps it, until another version is built
  with `--default`.

Removing a version is done by hand: delete its folder and its entry in
`versions.json`.

Other plugins see the version being built in the `versions` collection:
one entry `{version, title, aliases, list, versions}`, where `list` is
the URL of `versions.json` relative to the version's folder
(`../versions.json`) and `versions` the list after this build.

## Publishing with GitHub Actions

Since each build adds to the output folder, CI starts from the site as
published. This workflow keeps the site in a `gh-pages` branch (create
it once, empty: `git switch --orphan gh-pages && git commit
--allow-empty -m site && git push origin gh-pages`) and builds a version
for each tag `v*`, one folder per minor release (`v2.1.3` goes to
`2.1/`). Only the newest tag takes `latest` and the site root, so a
fix released for an older line (`v2.0.5` after `v2.1.0`) leaves them
where they are:

```yaml
# .github/workflows/docs.yml
name: docs
on:
  push:
    tags: ["v*"]

permissions:
  contents: write

jobs:
  docs:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0 # every tag, to find the newest
      # The published site, into the output folder.
      - uses: actions/checkout@v4
        with:
          ref: gh-pages
          path: site
      - run: cargo install --git https://github.com/lsdocs/lsdocs lsdocs
      - name: Build
        run: |
          version="${GITHUB_REF_NAME#v}"
          version="${version%.*}" # 2.1.3 -> 2.1
          newest=$(git tag --list 'v*' --sort=-v:refname | head -n 1)
          flags=()
          if [ "$GITHUB_REF_NAME" = "$newest" ]; then
            flags=(--alias latest --default)
          fi
          # Start the version's folder afresh: a rebuilt version keeps
          # no files its previous build had and this one does not.
          rm -rf "site/$version"
          lsdocs build -W version "$version" "${flags[@]}"
      - name: Publish
        working-directory: site
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add -A
          git commit -m "docs: ${GITHUB_REF_NAME}"
          git push
```

Then serve the `gh-pages` branch with GitHub Pages (the repository's
Settings, Pages, "Deploy from a branch").

## ReadTheDocs

ReadTheDocs versions projects itself: each of its versions is a separate
build, served at `/<language>/<version>/`. lsdocs works with it two ways.

**ReadTheDocs' versions.** Build each ReadTheDocs version as a plain
site, without the `versions` plugin. The `default` theme's version
picker then lists ReadTheDocs' versions (from its Addons' data), and
`READTHEDOCS_CANONICAL_URL` becomes the site's `base_url` (unless
`LSDOCS_BASE_URL` or `--base-url` gives one), so canonical links and the
sitemap point at ReadTheDocs' URLs:

```yaml
# .readthedocs.yaml
version: 2
build:
  os: ubuntu-24.04
  tools:
    rust: latest
  commands:
    - cargo install --git https://github.com/lsdocs/lsdocs lsdocs
    - lsdocs build -W --output-dir "$READTHEDOCS_OUTPUT/html"
```

**lsdocs' own versions inside one ReadTheDocs version**, for example a
protocol's versions published under ReadTheDocs' `latest`: configure the
`versions` plugin and build with `lsdocs build version`. ReadTheDocs
starts each build from an empty output folder, so fetch the versions
built before into it first (from a branch that keeps them, as in the
GitHub Actions example), build, and keep the result for the next build.
The picker then lists lsdocs' versions: lsdocs' own list always wins over
ReadTheDocs'.

ReadTheDocs also shows its own version menu (the "flyout"). A theme can
only change where it sits; to rely on the `default` theme's picker, turn
the flyout off in the project's Addons settings on ReadTheDocs.
