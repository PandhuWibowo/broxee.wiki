# Broxee

Broxee is a web browser with its own engine, written in Rust. Networking, HTML, CSS, layout, painting, image
decoding, compression and JavaScript are all written in this repository. The one borrowed piece is TLS
(`rustls` with `ring`), because hand-written cryptography puts users at risk.

Everything has to fit in **60 MB**: the binary on disk and peak RAM. Today the binary is 2.9 MB and a
2.6 MB stress page peaks at 49.6 MB, painted at 2x.

![Wikipedia rendered by Broxee](https://raw.githubusercontent.com/PandhuWibowo/broxee/main/docs/screenshots/wikipedia.png)

## Where things stand (2026-11-12)

- A macOS window that loads, lays out and paints real pages: Wikipedia, Hacker News, GitHub, MDN.
- Profiles (work and personal) with their own tabs, history, cookies and bookmarks.
- Tabs that sleep to disk, so RAM does not grow with the number of tabs.
- Session restore, a ⌘K palette, tab groups, pinned tabs, split view with 1, 2 or 4 panes.
- Forms, a first JavaScript interpreter, floats, `::before`/`::after`, `:hover` and `:focus`.
- The same binary is a CLI that prints the DOM, styles or layout, or renders a PNG, with timings and peak RAM.

## Pages

| Page | What it covers |
|---|---|
| [[Goals and Principles]] | What Broxee is for, the rules the project keeps, and why |
| [[History]] | How the project got here, milestone by milestone, with the numbers at each step |
| [[Architecture]] | Crates, the page pipeline, threads, and the data structures that keep memory low |
| [[Memory Budget]] | The 60 MB rule, how it is measured, and the fights it took to stay under it |
| [[Roadmap]] | Open issues, the proposed order, and what "done" means for each |
| [[Three Year Plan]] | 2027 to 2029: the web works, then safe and on every platform, then 1.0; with the memory plan and risks |

## Quick start

```bash
cargo run --release -- https://example.com --window    # open in a window (macOS)
cargo run --release -- https://example.com --png out.png --scale 2
cargo run --release -- https://example.com --layout    # every box and line with its position
make check                                             # fmt + clippy + tests + budget, as CI runs
```

The source of truth for details is the repository: `README.md` (support tables, budget log), `DESIGN.md`
(the UI), `docs/pipeline.md` (concurrency) and `CLAUDE.md` (invariants). This wiki tells the story around
them.
