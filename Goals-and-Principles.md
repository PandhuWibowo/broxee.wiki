# Goals and Principles

## The goal

A browser to use every day that is small, fast and easy to keep organised:

- **Work and personal kept apart** without thinking about it: separate profiles with their own tabs, history,
  cookies and bookmarks, and nothing shared between them that could link the two.
- **Organisable tabs**: groups, pinned tabs, drag to reorder, a ⌘K palette that reaches every tab, bookmark,
  history entry and command.
- **It remembers how you left it**: every pane, tab group and scroll position comes back after a restart.
- **Split view** up to four panes, each with its own profile.
- **Under 60 MB**, binary and RAM, however many tabs are open.

`DESIGN.md` turns this into a look and feel: quiet, flat chrome so the page carries the eye; an emerald
accent; one sidebar, one pane header, one menu style; no separate toolbar (the address field lives in the
sidebar); motion limited to hover states, a sliding panel and a fading palette.

## Principles

### 1. The 60 MB budget is not negotiable

The release binary and peak RAM on the stress page in `scripts/budget.sh` stay under 60 MB. CI fails the build
otherwise, on Linux and macOS. A feature that cannot fit is redesigned, not shipped with the limit raised.
See [[Memory Budget]].

### 2. Written here

Every part of the engine is written in this repository: HTTP, URL parsing, cookies, DEFLATE and Brotli, the
HTML tokenizer and tree builder, CSS parsing and cascade, layout, the glyph rasterizer, PNG/JPEG/GIF/WebP/SVG
decoders and the JavaScript interpreter. OS interfaces (AppKit, IOSurface, `getrusage`) are declared by hand
with `extern "C"` and `objc_msgSend`, not taken from binding crates.

The only exception is TLS. Data taken from elsewhere is kept as data: the Brotli dictionary (RFC 7932), the
VP8 tables (RFC 6386) and the Public Suffix List.

Why: every crate costs binary size, and owning the code means owning the memory. It is also what makes the
budget possible: a stock engine would not fit.

### 3. Measure, then decide

Every milestone records its numbers in README's budget log: binary size, peak RAM, and timings on the stress
page and real sites. Decisions that trade speed for size are written down with their numbers (for example,
`opt-level = 3` stays because `"s"` saves 0.31 MB but makes layout 55% slower). Windows are measured with
`footprint` on a real window, not only with the CLI.

### 4. Never panic on bad input

Real pages are malformed. Truncated tags, unknown entities, damaged images, corrupt session files: all of it
parses to something sensible, and damage gives a reload, not a crash.

### 5. A wrong answer is worse than a missing one

A CSS selector Broxee cannot evaluate is dropped, never approximated. A script with syntax the interpreter
does not know is skipped as a whole and logged. The page keeps working without it.

### 6. Privacy by structure

Profiles share nothing: switching profile closes idle connections and forgets TLS sessions. Third-party
cookies are blocked. Session cookies never touch the disk; cookie, session and tab files are 0600. Passwords
are never logged or written. Scripts see no cookies and cannot fetch yet; that is widened only on purpose.

### 7. Never drive the real desktop in tests

The owner works on the same machine. The browser is tested through `FakeScreen` with local files, and PNGs are
rendered from it when a visual check is needed. No synthetic keystrokes or clicks.

### 8. Clean code, every commit

Zero warnings (`cargo clippy --all-targets -- -D warnings`), `cargo fmt`, tests next to the code. No new
dependency without the owner's approval.
