# Screenshot History

How Broxee draws the same page as the engine grows. Every picture here was made on 2026-11-17 by checking out
a milestone commit, building it, and running

```bash
broxee https://news.ycombinator.com --png out.png --width 1280 --height 800 --scale 1
```

within a few minutes of the others. The page is the same for all of them (Hacker News that afternoon), so the
only thing that changes is the engine. Days where the picture did not change are left out.

The images live in the repository under
[`docs/screenshots/history`](https://github.com/PandhuWibowo/broxee/tree/main/docs/screenshots/history).

## 2026-11-07: the first commit (`24de485`)

![Hacker News rendered by Broxee's first commit](https://raw.githubusercontent.com/PandhuWibowo/broxee/main/docs/screenshots/history/2026-11-07-hacker-news.webp)

Text, links, colours and fonts, laid out as blocks and lines. Hacker News is a table, and there is no table
layout yet, so every row is a centred line of its own and the orange bar is missing.

## 2026-11-08: tables and presentational attributes (`46198f6`)

![Hacker News rendered by Broxee on 2026-11-08](https://raw.githubusercontent.com/PandhuWibowo/broxee/main/docs/screenshots/history/2026-11-08-hacker-news.webp)

Table layout and HTML's old presentational attributes (`bgcolor`, `width`, `align`) arrived the day before
(`cd25b52`). The orange bar, the ranked columns and the cream background are there. The square at the top left
is empty: the "Y" logo is a GIF, and Broxee can only decode PNG and JPEG so far.

## 2026-11-10: GIF, WebP and SVG (`89e603e`, #22)

![Hacker News rendered by Broxee on 2026-11-10](https://raw.githubusercontent.com/PandhuWibowo/broxee/main/docs/screenshots/history/2026-11-10-hacker-news.webp)

The big feature drop of #22 added GIF, WebP and an SVG subset, each decoded at the size it is drawn. The logo
appears. The same release brought forms, split view and the first JavaScript interpreter, none of which this
page shows.

## 2026-11-14: CSS background images (`f65c7d1`)

![Hacker News rendered by Broxee on 2026-11-14](https://raw.githubusercontent.com/PandhuWibowo/broxee/main/docs/screenshots/history/2026-11-14-hacker-news.webp)

The vote arrows are CSS background images. Broxee started drawing those (size, position and repeat) on this
day, kept by URL with the page's other images so a sleeping tab wakes with them.

## 2026-11-17: the window around it (`c1268cf`, #154, #155)

![Hacker News rendered by Broxee on 2026-11-17](https://raw.githubusercontent.com/PandhuWibowo/broxee/main/docs/screenshots/history/2026-11-17-hacker-news.webp)

This page has drawn the same way since 2026-11-15. The work since then is around it, in the browser rather
than the page renderer:

![Broxee's window on 2026-11-17](https://raw.githubusercontent.com/PandhuWibowo/broxee/main/docs/screenshots/history/2026-11-17-window.webp)

The window itself: the tab sidebar, the pane header and the page, all drawn by Broxee. Since the last picture,
links open in background tabs with ⌘-click, hovering a link shows its address, words in the address field
search the web, tabs keep downloading when you leave them mid-load, and scripts can follow redirects. See
[[History]] for the full list.

## Making a new picture

Rendering an old commit needs nothing but git and cargo:

```bash
git worktree add --detach /tmp/broxee-old <commit>
(cd /tmp/broxee-old && cargo build --release)
/tmp/broxee-old/target/release/broxee https://news.ycombinator.com --png old.png --width 1280 --height 800 --scale 1
```

Early commits name themselves `Broxee/0.1`, which some sites (Wikipedia among them) refuse, so Hacker News is
the page used here.
