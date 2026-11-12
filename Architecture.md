# Architecture

Broxee is a Cargo workspace of eleven crates, about 47,000 lines of Rust. Each crate is one stage or one
concern; the `shell` crate puts them together into the `broxee` binary.

## Crates

```
                         shell (broxee binary)
          ┌──────────┬──────────┼──────────┬──────────┬──────────┐
         net        html       css       layout     paint     platform
          │          │          │          │          │        (macOS)
        flate        │          │         font      image
                     └──── js ──┘
```

| Crate | Role |
|---|---|
| `flate` | DEFLATE, zlib, gzip, Brotli (RFC 7932 dictionary as data); CRC-32 with ARMv8 instructions when present, Adler-32 |
| `net` | URL parse and join, HTTP/1.1, TLS via `rustls`, keep-alive pool, chunked and compressed bodies, redirects, `file://`, cookie jars per profile, Public Suffix List |
| `html` | Byte-oriented tokenizer, entities, tree builder, the arena DOM, and the fast hasher shared with css, layout and paint |
| `css` | Parser, `@media`, selectors, cascade, computed values, grid values, presentational hints, UA and quirks sheets |
| `font` | TrueType/OpenType: advances, metrics, cmap 4 and 12, `.ttc`, glyph outlines |
| `layout` | Block, inline, flex, grid, tables, floats, positioning → flat lists of box and text fragments |
| `image` | PNG, JPEG, GIF, WebP, SVG; all decode straight to the drawn size |
| `js` | Lexer, parser, tree-walking interpreter over an arena heap, builtins, regex engine, DOM bindings through a `Host` trait |
| `paint` | Display list, glyph rasterizer and cache, image cache, parallel band compositing, streaming PNG writer |
| `platform` | The macOS window through the Objective-C runtime, `IOSurface` frames (empty on other OSes) |
| `shell` | CLI, the page pipeline (`engine.rs`), the browser (`browser.rs`), forms, scripts, sleeping tabs, palette, chrome drawing, fetch pool |

## From a URL to pixels

```
 URL ─► fetch HTML ─► parse DOM ─► forms + scripts ─► find sheets/images
                                                         │
                     ┌───────────── fetch pool (≤6) ─────┘
                     ▼
            fetch + parse each sheet (parallel) ─► join in document order
                                                         │
     cascade ─► layout ─► display list ─► glyphs + visible images ─► composite (bands) ─► present
```

| Stage | Mode | Thread |
|---|---|---|
| Load fonts | parallel with the HTML fetch | font loader |
| Fetch HTML, parse DOM | sequential | loader |
| Prepare form controls, run scripts | sequential, on a 64 MB-stack thread | loader |
| Fetch and parse stylesheets, fetch images | parallel, up to 6, sheets first; rules that cannot match are skipped while parsing | fetch pool |
| Join sheets | barrier, back in document order | loader |
| Cascade, layout | sequential | loader |
| Display list, glyph rasterizing | sequential | engine |
| Decode visible images | parallel per image | engine + scoped |
| Composite | parallel by horizontal band | one thread per core |
| Present | main thread only, via `dispatch_async_f` | main |

Full detail, including the ordering rules that must not break, is in `docs/pipeline.md`.

## Threads

- **Main**: the AppKit event loop and presenting frames. It never does engine work, so the window stays
  responsive.
- **Engine**: browser state, input, painting, the visible page. Owning all page data on one thread means no
  locks.
- **Loader**: one per page load, at most one at a time (for memory). It builds a `Loaded` alone and sends it
  whole. Dropping its channel cancels it at the next stage boundary.
- **Fetch pool, raster bands, font loader**: scoped helpers.

There is no async runtime. Blocking I/O on a few bounded threads is enough and keeps the binary small.

## Data structures that keep memory low

**Arena DOM.** Nodes live in a chunked vector and refer to each other by `NodeId`, an index. A node is 28 bytes
and owns no allocation: text, comments and attribute values live in shared buffers. Tag, id and class names
are interned.

**Computed styles are integers.** `Px` is 1/64 of a pixel, so `ComputedStyle` can be hashed and deduplicated;
each node stores a 4-byte style index. Lists and names (grid templates) live in interned tables.

**Cascade tricks.** Rules bucketed by id, class and tag; a counting bloom filter of ancestors that rejects most
descendant selectors without walking the tree; style sharing between identical siblings; a matched-rule cache;
custom properties resolved lazily and borrowed from the stylesheet text.

**Flat layout output.** Layout produces lists of box and text fragments, not a tree. A `TextFragment` is 24
bytes and keeps no vertical extent. Paint order is index ranges (`Layout::layers`), clipping is nested ranges
(`Layout::clips`), so positioned boxes cost nothing per fragment. Every box is laid out exactly once: flex
items and inline blocks are sized from memoized intrinsic widths, then laid out at their final size and moved.

**Images at drawn size.** Decoders stream rows into a scaler that outputs the drawn size. Only visible images
are decoded; the pixel cache is capped at 8 MB; pages keep only compressed bytes.

**Lock-free paint.** The glyph and image caches are written before compositing starts and only read during
it, so band threads share them without locks.

## The browser layer

- **One live page.** Only the visible tab is a `Loaded`. Every other tab is a file in `TabStore` holding what
  the page was built from, as it arrived (`net::Wire`), plus compressed images. Waking rebuilds it without the
  network in 5 to 45 ms. Derived data (styles, layout) is never stored.
- **One load at a time.** Navigating, switching tab or switching profile stops the running load, so a finished
  load always belongs to the visible tab.
- **Split view** keeps one live page: the focused pane. Other panes are pixels copied from the previous frame.
- **Profiles** each have a cookie jar, history, bookmarks and tabs, in their own folder. Switching profile
  calls `net::forget_sessions`.
- **The session file** (profiles, tabs, history, scroll positions) is rewritten atomically after each change
  and parsed as untrusted data.
- **The window** paints into one of two `IOSurface`s; the spare is released after a second idle. The pane
  header has its own layer so typing repaints a strip, not a frame.

## JavaScript

The interpreter is a tree-walker over a per-page arena heap, dropped with the page. There is no garbage
collector; instead there is an object ceiling, scopes of calls that made no closure are popped, and every
entry (script, handler, timer) has a step limit. Past a limit the page's scripts stop for good and the page
keeps working without them. Scripts run before styles; later DOM changes restyle and lay out again. Scripts
see no cookies and cannot fetch or navigate yet.
