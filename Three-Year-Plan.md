# Three-Year Plan (2027 to 2029)

> A proposal written on 2026-11-12, for the owner to edit. It assumes the pace so far (the owner plus a coding
> agent, issues closed in days rather than months) and the rules in [[Goals and Principles]]: everything
> written here except TLS, and **60 MB for the binary and peak RAM, never raised**. Dates are targets; the exit
> criteria are what counts.

## Where we start

After one week Broxee renders Wikipedia, Hacker News and GitHub, has profiles, sleeping tabs, split view,
forms and a first JavaScript interpreter, in a 2.9 MB binary that peaks at 49.6 MB on the stress page. What it
cannot do yet decides the plan:

| Gap | Why it matters |
|---|---|
| Web fonts, rounded corners, shadows, gradients, opacity, `z-index`, transforms | Modern sites look broken or flat |
| Modern JavaScript (classes, promises, modules), `fetch` | Most sites skip their scripts or cannot load data |
| A garbage collector | A page's heap only grows; long-lived web apps (mail, chat) hit the object ceiling |
| Incremental layout | Every change rebuilds the whole page |
| HTTP/2, a disk cache | Slower loads than other browsers on the same network |
| One process, no sandbox | A bug in a parser is a bug in the whole browser, with the user's files in reach |
| Complex scripts (Arabic, Devanagari, Thai), bidi, input methods | Much of the world cannot read or type |
| Video and audio | YouTube, news sites, calls |
| macOS only | Linux and Windows users cannot try it |
| Accessibility | Screen reader users cannot use it at all |

## The three years at a glance

| Year | Theme | Ends with |
|---|---|---|
| **2027** | The web works | **Broxee 0.5, "daily driver"**: the owner uses it for a month without opening another browser for the top sites they use |
| **2028** | Safe, fast and everywhere | **Broxee 0.9, public beta** on macOS, Linux and Windows, sandboxed, auto-updating |
| **2029** | A browser people choose | **Broxee 1.0**: sync, the organisation features that set it apart, accessibility, a stable release process |

Each year has a memory milestone too: the budget does not move, so every year also has to *find* memory for
what it adds.

---

## 2027: the web works

Goal: real sites look and behave right. The top 100 sites the owner and testers use render without layout
breakage, and their core flows (search, log in, read, post a comment) work.

### Q1 2027: how pages look

- **Web fonts** (#25): `@font-face`, WOFF2 and WOFF, font matching with per-character fallback, icon fonts,
  Figtree bundled for the chrome.
- **Paint** (#33): `border-radius`, `box-shadow`, gradients, partial `opacity` as a group, `z-index` and
  stacking contexts, 2D `transform`, `background-image`.
- **CSS gaps from README**: margin collapsing through parents, `vertical-align`, `position: sticky`,
  `calc()` in values, `:is()`/`:where()`/`:has()`, `@import`, `text-align: justify`, `word-break` and
  `overflow-wrap`.
- **Scrolling inside boxes** (`overflow: auto`/`scroll`): nested scroll containers in layout, paint and input.

Exit: a screenshot suite of 50 sites, compared against reference images, shows no box-level breakage on 40.

### Q2 2027: how pages behave

- **Incremental restyle and relayout** (#26), before anything else that makes the DOM change more often.
- **JavaScript language** (#27): classes, getters and setters, promises with a microtask queue,
  `async`/`await`, generators and iterators, destructuring and spread everywhere, ES modules.
- **Network from scripts** (#28): `fetch`, `XMLHttpRequest`, `document.cookie`, same-origin policy and CORS.
- **Forms** (#32): a real dropdown, selection and scrolling in fields, validation, multipart.
- **DOM breadth**: the APIs real frameworks touch first (`MutationObserver`, `IntersectionObserver`,
  `ResizeObserver`, `getBoundingClientRect` and friends, `history.pushState`, `URL`, `TextEncoder`,
  `AbortController`, keyboard and pointer events).

Exit: React, Vue and Svelte sample apps run unmodified; GitHub's modules load without syntax errors.

### Q3 2027: a JavaScript engine that lasts

The tree-walking interpreter over an arena was the right first step. Long-lived pages need more.

- **Bytecode compiler and VM** in `crates/js`: registers, inline caches for property access, hidden classes
  (shapes) so objects with the same layout share it. Target: 5x faster than the tree-walker on a fixed suite.
- **Garbage collector**: a precise, non-moving mark-sweep collector over the arena, incremental so marking
  never pauses a frame for more than 2 ms. The object ceiling stays, as a safety limit, not as the only one.
- **Memory**: the heap counts toward the page's memory; a tab that exceeds its share is slept or its scripts
  stopped, with a message.
- **Regex**: backtracking limits and a linear-time path for the common subset.

Exit: a mail-style app open for 8 hours keeps a flat heap; the stress page and GitHub stay under budget.

### Q4 2027: daily use

- **Text selection, copy, find in page** (#29).
- **HTTP disk cache per profile** (#30); **HTTP/2** (one connection per origin, HPACK, streams; written here,
  over `rustls`).
- **Split view finished** (#31): panes saved with the session, resizing, drag a tab onto a pane.
- **Downloads**: a downloads panel, files saved with a quarantine attribute, never opened automatically.
- **Content blocking** built in: a filter list engine (EasyList syntax subset) that blocks requests and
  hides elements, per-site off switch. It also *saves* memory and time on most sites.
- **Crash and hang recovery**: a page that panics or spins is stopped and the tab offers a reload; the
  browser never goes down with it.

**Milestone: Broxee 0.5, daily driver.** Exit: the owner uses it as their only browser for a month on macOS.
Budget log entry with the year's binary and RAM numbers.

---

## 2028: safe, fast and everywhere

Goal: people other than the owner can install it and trust it.

### Q1 2028: security model

A browser that parses untrusted input in one process with the user's files in reach is not something to
hand out. The usual answer (a process per site) costs memory per process; the plan has to fit 60 MB.

- **Two processes**: a small browser process (window, chrome, profiles, session, network, disk) and **one
  sandboxed content process** for the live page (parse, style, layout, paint, scripts). Only one page is live
  at a time already, so one content process is enough. The content process paints into the shared
  `IOSurface` and talks to the browser over a typed message channel with every message checked.
- **Sandbox**: macOS Seatbelt profile (no file system, no network, no new processes); seccomp-bpf on Linux;
  a restricted token and job object on Windows. Declared by hand, like the rest of the OS layer.
- **Profiles as a boundary**: a profile switch restarts the content process, so nothing from one profile's
  page survives into another's.
- **Fuzzing in CI** for every parser: HTML, CSS, URL, HTTP, cookies, images, fonts, JavaScript, the session
  and tab files. Crashes found are fixed before release.
- **Security review** of cookies, CORS, mixed content, `Secure` contexts, certificate errors (a clear
  interstitial, no click-through on HSTS sites), HSTS preload list as data.

Exit: the content process is sandboxed on macOS; the two-process window stays under 60 MB peak on GitHub.

### Q2 2028: Linux and Windows

- **Linux window** (#34): Wayland with `xdg-shell` and an X11 fallback, shared-memory frames, xkb, clipboard,
  HiDPI, fontconfig-free font discovery.
- **Windows window**: Win32, DIB sections, input, clipboard, DirectWrite-free font loading through our own
  font crate.
- **Release builds** for all three, budget measured on each, recorded in README.

Exit: `broxee --window` browses the screenshot suite on all three; CI runs the budget on all three.

### Q3 2028: text for everyone

- **Text shaping** written here: OpenType `GSUB`/`GPOS` for ligatures, kerning and marks; Arabic joining,
  Indic reordering for the main scripts; CJK line breaking.
- **Bidi** (Unicode Bidirectional Algorithm) in layout and selection.
- **Input methods**: macOS `NSTextInputClient`, Linux text-input protocol, Windows IMM, for typing Chinese,
  Japanese and other scripts in forms.
- **System fallback fonts** found per character, loaded only when a page needs them.

Exit: Arabic, Hindi, Thai, Japanese and Chinese Wikipedia front pages render and can be searched from the
page.

### Q4 2028: media and performance

- **Video and audio** through the OS decoders (VideoToolbox and AudioToolbox on macOS, Media Foundation on
  Windows, a decision recorded for Linux), declared by hand. Containers (MP4, WebM) parsed here. Frames
  decoded at drawn size and never more than two buffered.
- **Canvas 2D** on the existing rasterizer.
- **Performance pass**: parallel cascade per subtree, streaming HTML parsing (render before the whole page
  arrives), time to first paint on the top sites recorded.
- **Auto-update**: signed releases (the key in the release pipeline, the check in the binary), notarized on
  macOS, a staged rollout.

**Milestone: Broxee 0.9, public beta** on three platforms. Exit: 1,000 people use it for a week; crash rate and
memory reported only when the user opts in, with nothing that identifies them.

---

## 2029: a browser people choose

Goal: the reasons to pick Broxee over a larger browser are clear and finished.

### Q1 2029: organisation, finished

- **Workspaces**: a profile can hold named sets of tabs and split layouts (for example "Project A",
  "Reading"); switching is instant because only one page is live.
- **Bookmarks**: nested folders, import from Chrome, Firefox and Safari, tags, quick search ranked with
  history.
- **Tab search and cleanup**: tabs not seen in a week offered for closing into history, never closed without
  asking.
- **Reader mode** written on the existing layout engine.

### Q2 2029: sync and passwords

- **Sync, end-to-end encrypted**: bookmarks, history, open tabs, settings, per profile. The server stores only
  ciphertext; keys never leave the user's devices. Crypto from `ring` (already in the build through
  `rustls`), the protocol and storage written here. A self-hostable server.
- **Password manager**: per profile, stored with the OS keychain's protection, filled only on the exact site,
  never logged. Passkeys (WebAuthn) through the platform authenticator.

### Q3 2029: accessibility

- **Screen readers**: the accessibility tree from the DOM and layout, exposed through `NSAccessibility`,
  AT-SPI and UI Automation.
- **Keyboard everywhere**: sidebar rows get their own focus, every action reachable without a mouse.
- **Zoom, minimum font size, reduced motion, high contrast** honoured in pages and chrome.
- Audited against DESIGN.md and WCAG 2.2 AA for the chrome.

### Q4 2029: 1.0

- **Web compatibility**: Web Platform Tests run in CI for the areas Broxee supports, with a pass rate tracked
  per area.
- **Extensions, minimal**: a small, declarative API (content scripts and user styles per site) only if it
  fits the budget; no full WebExtensions.
- **Release process**: a stable channel every six weeks, a beta channel, security fixes within days.

**Milestone: Broxee 1.0.** Exit: the screenshot suite passes on 95 of 100 sites; budget passes on three
platforms; no known security bug older than 30 days.

---

## The budget over three years

The 60 MB limit does not move, so the plan needs room. Today: binary 2.9 MB, stress page 49.6 MB, window 45 to
54 MB peak on heavy pages.

| Area | Binary (target) | RAM pressure | Where the memory comes from |
|---|---|---|---|
| Web fonts, shaping | +0.4 MB (Figtree included) | font files per page | fetch only used fonts; drop font data with the page |
| Bytecode VM, GC | +0.8 MB | heap no longer grows forever | the GC is what keeps long-lived pages under budget |
| HTTP/2, cache | +0.3 MB | none in RAM | cache streamed from disk |
| Content process | small | a second process (~3 to 5 MB base) | one content process, not one per site; content blocking removes ads and trackers |
| Media | +0.3 MB (containers only) | two decoded frames | OS decoders, frames at drawn size |
| Three platforms | per-platform | frame buffers | at most two frame buffers everywhere |
| **Total binary in 2029** | **under 8 MB** | | |

RAM rules to keep the window under 60 MB as features land:

1. **A page's memory is accounted** (DOM, styles, layout, JS heap, images, fonts) and capped; past the cap the
   page is slept, never the browser.
2. **Frame surfaces are the largest single cost** (16 MB each at Retina). Partial repaint and the header layer
   already reduce how often both exist; a future step is painting only damaged regions.
3. **Every quarter ends with a footprint measurement** on a sequence of heavy pages on each platform, recorded
   in README.

## Risks

| Risk | What could happen | Plan |
|---|---|---|
| Scope | The web platform is enormous; any one area can absorb a year | Exit criteria per quarter are real sites, not specs; anything not needed by the screenshot suite waits |
| JavaScript speed | A tree-walker is too slow for app-like sites | The bytecode VM is a whole quarter, not a side task |
| Memory with two processes | The sandbox costs more than the headroom | Measure a prototype in Q4 2027 before committing; fall back to in-process hardening (fuzzing, limits) if it does not fit |
| Media codecs | Writing H.264/AV1 decoders here is years of work and has patent questions | Use OS decoders through hand-declared interfaces, as the window layer does |
| Security | One parser bug exposes users | Fuzzing from Q1 2028, sandbox before the public beta, never ship the beta without both |
| Single maintainer | The owner's time is the limit | Keep the code small and documented (this wiki, `CLAUDE.md` invariants); every milestone recorded with numbers |

## How progress is tracked

- **Issues and milestones on GitHub**, one milestone per quarter, named after the quarter's theme.
- **README budget log**: one row per merged milestone, with binary size and RAM before and after.
- **Screenshot suite**: a fixed list of sites rendered by `broxee --png`, compared with reference images,
  run weekly; its pass count is the headline compatibility number.
- **This page** is revised at the end of each quarter: what landed, what moved, and why.

Near-term work, issue by issue, is on [[Roadmap]].
