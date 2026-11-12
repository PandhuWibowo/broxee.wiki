# Roadmap

The original roadmap in README is done: networking, HTML, CSS, layout, painting, browsing, JavaScript, and the
product features (profiles, sleeping tabs, session restore, ⌘K, cookies, bookmarks, tab groups, split view,
forms). What remains is making real pages look and behave right, and making the browser complete enough to
use all day.

This page is the near term: the open issues, in a **proposed** order. The owner decides the order. The long
view, year by year to 1.0, is the [[Three Year Plan]]; the issues below make up most of its 2027, and #34 is in Q2 2028.

## Next up

### #25 Web fonts: `@font-face` (WOFF2, WOFF) and bundling Figtree

Most sites bring their own fonts, and today every page falls back to Arial while icon fonts show letters. The
chrome also waits on Figtree, which DESIGN.md calls for, to draw ⌘ ⇧ ⌥ as glyphs.

- Parse `@font-face`; load WOFF2 (Brotli already exists; the glyph transforms need writing), WOFF and TTF/OTF.
- Fetch only fonts that styled text actually uses; they count in page memory and sleeping tabs.
- Match by family, weight and style, with fallback per character.
- **Done when:** a WOFF2 fixture renders in its font, an icon font draws icons, the chrome uses Figtree, budget
  passes with binary size measured before and after.

## Then: how pages look

### #33 Paint: border-radius, shadows, gradients, opacity, z-index, transforms, background images

Rounded buttons, translucent overlays and stacked menus are everywhere; without them pages look broken or flat.
`z-index` has to fit the "positioned boxes cost nothing per fragment" invariant. **Done when:** reference PNG
tests per property, composite time on the stress page within +10%.

### #26 Incremental restyle and relayout after DOM changes

Every keystroke, toggled class or timer rebuilds all styles and the whole layout. This matters more once
`:hover` and scripts animate. **Done when:** typing on a long page costs a fraction of a full layout, and a
property test shows incremental results equal a full rebuild.

## Then: how pages behave

### #27 JavaScript: classes, getters/setters, promises, async/await, generators, modules

Whole scripts are skipped today when they use modern syntax; GitHub ships `type=module`. Limits stay: heap
ceiling, step limit, a microtask limit per task.

### #28 JavaScript: fetch, XMLHttpRequest and document.cookie

Search suggestions, "load more" and single-page apps need the network. Cookies come from the profile's jar with
third-party cookies blocked; same-origin policy and CORS enforced.

### #32 Forms: select dropdown, scrolling and selection in fields, validation, multipart

A real dropdown, text fields that scroll to the caret, selection, `required` and friends.

## Then: daily-use features

### #29 Select and copy text, find in page (⌘F)

Selection stored as (text node, offset) so it survives relayout.

### #30 HTTP disk cache, one per profile

Repeat visits and back/forward without refetching. Responses stored as they arrived; nothing shared between
profiles; no cookies or `Authorization` responses cached.

### #31 Split view: panes saved with the session, tabs marked, drag onto a pane, resize

The remaining parts of DESIGN.md section 7.

## Later

### #34 Window on Linux (Wayland, X11) and Windows

The engine is portable; only `crates/platform` is macOS-only. Wayland and X11 declared by hand, as on macOS,
behind the same `Screen` trait.

## Why this order

1. **Fonts and paint first** because they change how every page looks, and they are self-contained.
2. **Incremental layout before more JavaScript**, because richer scripts and `:hover` multiply full rebuilds.
3. **JavaScript features before network access**, since `fetch` is mostly used from promise-based code.
4. **Daily-use features** (selection, cache, split view polish) can land in any order once pages render well.
5. **Other platforms last**, once the macOS browser is something to use every day.

## Known gaps not yet in an issue

From README's "Known issues" and support tables: margin collapsing through parents, `z-index` and `sticky`,
`vertical-align`, `text-align: justify`, bidi, `:is()`/`:where()`/`:has()`, `calc()` in property values,
`@import` and `@keyframes`, web search from the palette, bookmark import and nested folders, keyboard focus for
sidebar rows, GIF and WebP animation.
