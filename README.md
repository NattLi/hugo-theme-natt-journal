# Moss Journal

A Hugo journal theme built on [Stack](https://github.com/CaiJimmy/hugo-theme-stack). It adds a spacious homepage, a compact navigation bar, a responsive image grid, and a green light and dark palette. Stack supplies article pages, archives, search, and other blog features.

![Moss Journal demo homepage](https://raw.githubusercontent.com/NattLi/hugo-theme-natt-journal/main/images/screenshot.png)

Homepage preview captured from the Moss Journal example site. Image credits are in [NOTICE.md](NOTICE.md).

The display name was previously Natt Journal. The Hugo module path remains unchanged. The published v0.1.0 release uses the previous display name.

[中文说明](README.zh-CN.md)

[Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md)

## Design

Moss Journal gives Stack a journal focused homepage with a large title and introduction, a compact navigation bar, and a responsive image grid. The grid includes category and tag links, and an optional featured article can appear above it. Journal colors, avatar, and image corners can be configured for each site. Article pages, search, and archives continue to use Stack as their foundation.

## Requirements

- Hugo Extended 0.157.0 or newer
- Go and Git for Hugo Modules

Hugo Extended 0.157.0 and 0.158.0 were used for the release readiness checks. See the [check report](docs/release-readiness.zh-CN.md).

## Run the example locally

From the theme directory, run the following command.

```sh
hugo server --source exampleSite
```

The example uses a local Go module replacement in `exampleSite/go.mod` to load the theme from the parent directory.

## Install in a Hugo site

Initialize the site's module if it does not already have one.

```sh
hugo mod init example.org/my-blog
```

Add the theme to the site's `hugo.toml`.

```toml
[[module.imports]]
  path = "github.com/NattLi/hugo-theme-natt-journal"
```

Once a release is published, pin it with `hugo mod get github.com/NattLi/hugo-theme-natt-journal@v0.1.0`. The module imports Stack v4.0.2. Commit the site's `go.mod` and `go.sum` with its configuration.

To use an unpublished checkout in another Hugo site, add a local replacement after initializing the site module.

```sh
go mod edit -require=github.com/NattLi/hugo-theme-natt-journal@v0.0.0
go mod edit "-replace=github.com/NattLi/hugo-theme-natt-journal=/absolute/path/to/hugo-theme-natt-journal"
hugo server
```

Remove the replacement with `go mod edit -dropreplace=github.com/NattLi/hugo-theme-natt-journal` when switching to a published version.

## Configure the journal

```toml
title = "My Journal"
defaultContentLanguage = "en"

[params]
  mainSections = ["post"]
  description = "A journal of places and ideas."

  [params.journal]
    subtitle = "A journal of places and ideas."
    avatar = "images/journal-mark.svg"
    imageRadius = 14

    [params.journal.colors]
      accent = "#bbec55"
      ink = "#163728"
      muted = "#54685a"
      line = "#dce5d9"
      accentInk = "#285b2b"
      accentContrast = "#173724"
      background = "#ffffff"
      header = "#ffffff"

    [params.journal.darkColors]
      accent = "#bbec55"
      ink = "#e9f4e3"
      muted = "#b2c7b2"
      line = "#47634c"
      accentInk = "#bbec55"
      accentContrast = "#173724"
      background = "#192e21"
      header = "#213a2a"

  [params.colorScheme]
    default = "auto"
    toggle = true

  [params.footer]
    since = 2024
    customText = "Notes from my journal."
```

Colors accept six digit hex values. `accentContrast` sets the text color on the accent background. `imageRadius` is in pixels and defaults to 14. The avatar can be placed in the site's `static/` directory. The included journal mark is used by default. The subtitle falls back to `params.description`.

Configure navigation with Hugo's main menu. A page reference links to the corresponding content page.

```toml
[[menu.main]]
  identifier = "home"
  name = "Home"
  pageRef = "/"
  weight = 1

[[menu.main]]
  identifier = "archives"
  name = "Archives"
  pageRef = "/archives"
  weight = 2
```

The homepage lists the site's main sections. Category and tag labels link to their taxonomy pages. Set `image` in a post's front matter to a page resource, an asset, a static path, or an HTTP URL. Posts without an image receive a placeholder. Set `featured = true` on a post to display it as a feature above the grid when it appears on the first page. Only the first such post on that page is featured.

For processable images in page bundles or `assets/`, Hugo generates responsive image sizes for the grid. Static files use their original size. Add `imageAlt` when the image needs a text description.

```toml
+++
title = "A walk in the hills"
date = 2025-06-18
image = "cover.jpg"
categories = ["Places"]
tags = ["Walking"]
featured = true
+++
```

## Archives and search

Create `content/archives/index.md` with `layout = "archives"` and a title. Create `content/search/index.md` with the following front matter.

```toml
+++
title = "Search"
layout = "search"
type = "page"
outputs = ["HTML", "JSON"]
+++
```

Add these pages to the main menu as needed. The search page's JSON output supplies Stack's browser search script. The example site includes both pages and a menu entry for About.

## Styles and translations

Journal styles live in `assets/scss/journal.scss`. To add site styles, create `assets/scss/custom.scss` in the site and include the Journal styles before your own rules.

```scss
@import "journal.scss";
```

The theme includes English and Chinese translations. Use `defaultContentLanguage = "zh"` for Chinese. Add site translations in `i18n/` to override individual strings. Stack translations remain available through the module.

The Stack `head/custom.html` partial remains available for site additions to the page head. Related posts use the site's `related` settings and are ordered by distance from the article date. The theme provides default weights for keywords, dates, and tags.

## License and credits

Moss Journal is distributed under GPL-3.0-only. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md). Theme Stack was designed by [Jimmy Cai](https://jimmycai.com). The sample illustrations were created for this theme.

The preview images use the original illustrations in `exampleSite/`. See [NOTICE.md](NOTICE.md) for attribution.
