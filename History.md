# History

Broxee went from an empty folder to a browser that renders Wikipedia, GitHub and Hacker News in about a week.
This page follows that path in the order things were built, with the numbers recorded at each step (all from
README's budget log). "Stress page" means the generated 2.6 MB, 360k-node page in `scripts/budget.sh`.

## Phase 1: an engine that can read a page (2026-11-06)

**Networking, then HTML.** URL parsing and joining, HTTP/1.1 over TCP, TLS through `rustls`, redirects,
chunked bodies, `file://`. Then the tokenizer, entity decoding and a tree builder with implied end tags.

The first DOM used `Vec` children and owned strings: the stress page peaked at **55.8 MB** from parsing alone,
almost the whole budget. Rewriting it with linked children, `u32` ids, interned names and tokens borrowed from
the input halved that to **27.0 MB**. That rewrite set the pattern for everything after: an arena of small
nodes that refer to each other by index and own no allocation.

**CSS.** Parser, `@media`, selector matching and cascade, with an ancestor bloom filter and style sharing from
the start. Wikipedia: 476 rules, 5.7 ms cascade.

**Layout.** Block and inline layout, line breaking, font metrics read from TrueType files. Text fragments were
slimmed to 24 bytes; before that the stress page reached 47 MB, after it **37.0 MB**.

## Phase 2: pixels and a window (2026-11-07)

**Paint and the window.** A display list, an anti-aliased glyph rasterizer with a cache, and compositing in
parallel horizontal bands. The macOS window is driven through the Objective-C runtime and frames are painted
straight into an `IOSurface`. The first version showed frames as a `CGImage`, which held each frame three
times (63 MB for a near-empty page); painting in place removed both copies. The budget test now paints at 2x:
**58.3 MB**, too close. Moving to 28-byte DOM nodes with text and attribute values in shared buffers brought it
to **48.7 MB**.

**Browsing.** Scrolling, links, history, the address field, a header, double-buffered frames.

**More CSS and layout, the same day:** sibling combinators, `:nth-*`, `:not`, attribute operators,
positioning, overflow clips, custom properties, flex, inline-block, grid, tables, presentational hints and
quirks mode. Custom properties alone grew GitHub's rule count 2.5x; the first version took 84 ms and 49 MB,
and lazy resolution plus shared variable sets brought it to 24 ms and 39 MB.

A key idea from this phase: **rules that cannot match are never kept.** Before parsing stylesheets, the DOM's
tags, ids and classes are collected, and any rule needing a name the page lacks is skipped. GitHub's home page
uses 2,139 of its 30,309 rules; painted peak went from 60.2 to 40.5 MB.

**Compression and images.** `flate` (DEFLATE, zlib, gzip, later Brotli), keep-alive connections. GitHub's 28
stylesheets went from 3.5 s one after another to 0.23 s with parallel fetches, reused connections and gzip.
The `image` crate decodes PNG and JPEG (baseline and progressive) straight to the size they are drawn at,
never full size. A 12-megapixel photo drawn 400 px wide: 172 → 21 ms, 18 MB peak for the whole process.

## Phase 3: a browser, not a renderer (2026-11-07)

The product features came in quick succession, each closing an issue:

| Issue | What landed |
|---|---|
| — | Tabs that sleep to disk: a background tab is its sources as received plus compressed images, in a private file. RAM no longer grows with tabs. Profiles and session restore |
| #1 | Window peaked at 60 to 61 MB after a heavy page: macOS malloc kept freed memory dirty. Fixed by re-executing with `MallocSpaceEfficient=1` (see [[Memory Budget]]) |
| #2 | Loading blocked the whole browser. Loads moved to their own thread, with stop |
| #3, #4 | Addresses with spaces; one retry when example.com reset a fresh connection |
| #5 | ⌘K palette: tabs in every profile, history, commands, a typed address, fuzzy ranking |
| #6 | Cookies per profile (RFC 6265bis), third-party cookies blocked, Public Suffix List built in |
| #20 | Keyboard focus for links, with a focus ring |
| #8 | Bookmarks: ⌘D, ⌘⌥B panel, search through ⌘K |
| #9 | Sidebar: groups, pinned tabs, dragging, folding, resizable width |
| #11 | Profiles can be added, renamed, recolored and removed |
| #10 | ⋯ menu and tooltips |
| #16, #19 | GitHub's CSS: rules dropped from their selector text before parsing; 15.0 → 11.7 ms and 155k → 34k allocations |

## Phase 4: speed and polish (2026-11-08)

| Issue | What landed |
|---|---|
| #17 | The display list skips runs of fragments out of view: 0.65 → 0.01 ms a frame on the stress page at any scroll position |
| #18 | Glyphs placed on quarter pixels: even spacing for small text (gap deviation 0.50 → 0.15 px) |

## Phase 5: the big feature drop (2026-11-10, PR #22)

| Issue | What landed |
|---|---|
| #14 | GIF, WebP (lossy, lossless, alpha, first animation frame) and an SVG subset, all decoded at drawn size. A 4000x3000 lossless WebP costs about 4 MB to decode instead of 48 |
| #15 | The pane header in its own layer: typing paints a 36-point strip, not the 16 MB frame |
| #13 | Forms: text fields, passwords, text areas, checkboxes, radios, selects, buttons, GET and POST |
| #7 | Split view with 1, 2 or 4 panes, each with its own profile. Only the focused pane is a live page; the others are pixels from the previous frame |
| #12 | JavaScript, written here (lexer, parser, tree-walking interpreter over a per-page arena) with a subset of the DOM. Binary 2.4 → 2.9 MB. GitHub with its scripts: 32 MB peak |

## Phase 6: CSS that real pages need (2026-11-12)

| Issue | What landed |
|---|---|
| #23 (PR #35) | Floats and clear, block formatting contexts. Each float laid out once, in place. Layout +4%, binary +16 KB. Wikipedia's infobox floats right |
| #24 (PR #36) | `::before`/`::after`, `:hover`, `:active`, `:focus`, `:focus-visible`, `:focus-within`, `outline`. A pointer move restyles only when a rule can see the change |

## Phase 7: what modern pages are made of (2026-11-13 to 14)

| Issue | What landed |
|---|---|
| #37 | Web fonts: `@font-face`, WOFF and WOFF2 (with the glyf/loca/hmtx transforms), `unicode-range`; Figtree bundled for the interface |
| #33 | Rounded corners, shadows, gradients, opacity and 2D transforms, then CSS background images with size, position and repeat |
| #26 (PR #43) | Incremental layout: after a DOM change only the affected box is laid out again, checked against a full pass by a randomized test |
| #27 (PRs #45, #46) | JavaScript classes, getters and setters, iterators, regex lookaround, then promises, async/await and generators on a statement machine |
| #28 (PR #48) | `fetch`, `XMLHttpRequest` and `document.cookie`, with same-origin rules and CORS |
| #29, #30 | Selecting and copying page text and find in page; an HTTP disk cache per profile |
| #32 | Forms: select dropdowns, list boxes, field scrolling and selection, validation, multipart |

## Phase 8: proving it stays right (2026-11-15)

| Issue | What landed |
|---|---|
| #51 (PR #151) | Function bodies parsed on their first call: singapay.id 40.3 → 27.0 MB on the CLI, 63 → 52 MB in a window. Sleeping tabs share stylesheets, scripts, fonts and images: six tabs in 1.7 MB instead of 2.9 MB |
| #148 (PR #152) | The site regression suite: 22 saved pages replayed with a frozen clock and the bundled font, compared tile by tile in CI on macOS and Linux |
| PR #153 | Sine, cosine and exp with the same bits on every platform, after one bit of libm moved SVG arc pixels |

## Phase 9: using it every day (2026-11-17, PRs #154 and #155)

Using Broxee for everyday browsing found what the test pages did not. See [[Screenshot History]] for the
window as it looks now.

| Issue | What landed |
|---|---|
| #135 | ⌘-click and middle click open background tabs in click order, ⌘⇧-click in front, `target=_blank`; hovering a link shows its address |
| #126 | One error page per cause (DNS, refused, timed out, unreachable, redirects, certificate) and "You're offline", which reloads when a network is back |
| #101 (part) | `<base href>` and `<base target>`, `Refresh` and `<meta http-equiv=refresh>`, `<noscript>` hidden and inert |
| #136 (part) | ⌘↑ ⌘↓ to the top and bottom, ⌘← ⌘→ back and forward |
| #98 (part) | Words in the address field, or Enter in ⌘K when nothing matches, search the web (Bing) |
| | Tabs left mid-load keep downloading without building and become a sleeping file that builds on return; never a second live page |
| | The root's and `<body>`'s overflow belong to the viewport: a site went blank below the first screen |
| #59 (part) | Images scripts add or point elsewhere (lazy loading) are fetched by source, at load or later |
| #112 (part) | A complete JavaScript `Date` in the system time zone (UTC in replays), ToPrimitive with hints, `location` and `navigator` fields |
| | Scripts navigate like a link the page followed (redirect pages, "go" buttons), at most 10 hops without input |
| | `clip: rect()` hides skip links; the User-Agent starts with `Mozilla/5.0`; recorded test pages lose any Google API key (#155) |

## Lessons that shaped the code

- **Memory is mostly how data is laid out, not how much of it there is.** The stress page went 55.8 → 27.0 MB
  from the DOM rewrite and 58.3 → 48.7 MB from 28-byte nodes, with the same content: indices instead of
  pointers, shared buffers instead of per-node strings.
- **Do less, not faster.** The biggest wins skipped work entirely: unmatched rules never parsed, images never
  decoded at full size, off-screen fragments never visited, sleeping tabs never in RAM.
- **Measure the real window.** The CLI said 49 MB while the window hit 74 MB, because macOS resized the window
  after the first frames and every surface was rebuilt while the old one was still on screen.
- **Freed memory is not returned memory.** The 60 MB peak in #1 was garbage the allocator kept, not live data.
- **Real use finds what tests do not.** A week of test pages never caught a site going blank below the first
  screen, search results that were blank pages, or icons that scripts add. One afternoon of browsing did.
