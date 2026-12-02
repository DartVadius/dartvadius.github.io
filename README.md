# dartvadius.github.io

A developer blog: how Terrella's screens work, how its maps are made, the data
behind them, and #30DayMapChallenge posts. Three languages — English at the
root, Ukrainian under `/uk/`, Russian under `/ru/`.

## How it is built

`python3 build.py` (standard library only) reads `content/`, `templates/` and
`static/`, and writes the whole site into `docs/`, which GitHub Pages serves
(Settings → Pages → Deploy from branch → `main` / `/docs`). `docs/` is wiped
and regenerated on every run — never edit it by hand, and commit it together
with the sources.

`python3 build.py --drafts` also builds posts marked `draft: true`, for a local
preview: `cd docs && python3 -m http.server`.

The generator is a fork of `platizhka-site/build.py`, reshaped for a site whose
home page is the post list. The design source of truth is the mock in
`design/screens/` (`home.html`, `post.html`); `static/site.css` was lifted from
its `blog.css`.

Files under `root/` are copied verbatim to the site root: the Search Console
verification file and the IndexNow key. Do not delete them.

## Telling search engines

Google: Search Console reads `sitemap.xml` (submitted 2026-10-30). Bing was
imported from Search Console the same day. After a push has gone live,
`python3 notify.py` pings IndexNow with every sitemap URL (or
`python3 notify.py /<slug>/ /uk/<slug>/ /ru/<slug>/` for just a new post);
IndexNow engines share submissions, so one ping covers Bing and the others.

## Feeds

`/feed.xml`, `/uk/feed.xml`, `/ru/feed.xml` — RSS 2.0, the newest 20 posts of
that language with their full text and absolute image URLs. Linked from every
page's `<head>` and footer.

## URLs — decided once

Pages cannot redirect, so a URL that ships is kept.

| URL | page |
|---|---|
| `/`, `/page/N/` | the post list, 10 per page; page 1 opens with the hero |
| `/tag/<tag>/` | every post with that tag |
| `/<slug>/` | a post |
| `/uk/…`, `/ru/…` | the same in the other languages |

The slug is the post's file name and is the same in every language — that is
what links translations to each other. A post missing in a language is simply
absent there, and the language switch leaves that language out.

## Adding a post

Create `content/<lang>/posts/<slug>.html`: a `key: value` header, a line `---`,
then the body as plain HTML.

```
title:       <title>, <h1>, og:title
description: meta description; also the line under the title on the post
summary:     the one line shown in post lists
date:        YYYY-MM-DD (a future date fails the build, except for drafts)
tags:        comma-separated keys from site.json "tags"; the first is the one
             shown on the card. Must be the same in every language.
cover:       optional, e.g. /assets/img/posts/<slug>/cover.webp (16:9)
cover_alt:   optional
cover_in_post: optional, false — the cover shows only in lists and link
             previews, not at the top of the post
updated:     optional, YYYY-MM-DD
draft:       optional, true
```

Body blocks the stylesheet knows: `<h2>`, `<p>`, `<figure>` + `<figcaption>`,
`<figure><div class="pair">…</div></figure>` for before/after,
`<div class="note">`. A looping clip is
`<video data-autoplay muted loop playsinline preload="none" poster="…">`
(`data-autoplay`: the page script starts it unless the reader asked for reduced
motion) with an
MP4 of a few MB at most; anything long goes to YouTube (nocookie).

A post may also be `content/<lang>/posts/<slug>.md` — the same header, then a
Markdown body (python-markdown with `extra`: tables, footnotes, attributes, raw
HTML). It needs `pip3 install --user markdown`; a site with only `.html` posts
builds on the bare standard library. In a `.md` post write figures, pairs and
notes as plain HTML blocks — Markdown is not processed inside them. Quotes and
dashes are not auto-converted: type «», — and ’ yourself.

Images for a post go to `static/img/posts/<slug>/` and are served from
`/assets/img/posts/<slug>/`.

## Decisions (owner, 2026-10-30)

- A blog on github.io, no own domain; under the nickname **dartvadius**.
- No menu, no About, no Terrella page: header = name + language switch; the
  app is linked in the footer and in a block at the end of each post.
- Dark theme only, but every colour is a token in `site.css` so a light theme
  is one more block.
- Public texts do not stress Android: iOS versions are planned.
- Posts are written lightly, without officialese, for readers who are neither
  programmers nor cartographers.
