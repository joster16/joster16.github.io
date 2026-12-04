# Hairline

A small, dependency-free Hugo theme: system fonts, hairline rules, monospace
dates, automatic light/dark mode. The home page groups posts into columns by
tag; the blog page is a chronological archive by year.

Needs Hugo 0.146 or newer (standard or extended).

## Install (replacing Risotto)

1. Copy this folder to `themes/hairline/` in your site.
2. Delete `themes/risotto/`.
3. In your `hugo.toml`, set `theme = "hairline"`, and remove Risotto-only
   settings (`[params.theme]`, `[params.about]`, `[[params.socialLinks]]`).
4. Copy the `[params]` and `[markup]` blocks from `exampleSite/hugo.toml` into
   your `hugo.toml`. The `[markup]` block **must** be in your site config:
   Hugo ignores markup settings in a theme.
5. `hugo server -D` and check it.

Your content doesn't change. Posts stay in `content/post/`.

## Config

| Setting | What it does |
|---|---|
| `params.mainSections` | Section(s) that feed the home page. Default: `post`, `posts`, `blog`. |
| `params.homeTags` | Home-page columns, in order. Empty = every tag, most-used first. |
| `params.showUntagged` | Adds an "Other" column for posts without tags (default `true`). |
| `params.dateFormat` | Date format on the home page (default `Jan 2`). |
| `params.author` | Name in the footer copyright. |
| `params.links` | Footer links: `[[params.links]]` with `name` and `url`. |
| `menus.main` | Header links. External `url`s work (e.g. Photography → Flickr). |

## Writing

Front matter a post can use:

```toml
+++
title = 'ESP32 ADC linearity'
date = 2026-11-30
draft = false
tags = ['Instrumentation', 'Firmware']   # decides which home columns it's in
math = true      # optional: load KaTeX for this post
toc = true       # optional: table of contents (posts over ~400 words)
+++
```

- A post with two tags appears in two columns.
- Math: `$inline$`, `\(inline\)`, `$$block$$`, `\[block\]`. KaTeX loads from
  the jsDelivr CDN only on pages with `math = true`.
- An image title becomes a caption: `![alt text](plot.svg "Figure 1: Error vs temperature")`.
  Images can sit next to the post in a page bundle (`content/post/my-post/index.md` + `plot.svg`).

## Customise

All colours, fonts and sizes are CSS variables at the top of
`assets/css/main.css` (light values in `:root`, dark ones in the
`prefers-color-scheme: dark` block). To override without editing the theme,
copy `assets/css/main.css` to your site's own `assets/css/main.css`; Hugo
prefers the site's copy. The same works for any template in `layouts/`.

The code-highlighting colours at the end of `main.css` were generated with
`hugo gen chromastyles --style=github` (light) and `--style=github-dark`
(dark). Swap in another Chroma style the same way.
