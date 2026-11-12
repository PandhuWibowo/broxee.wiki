# Memory Budget

## The rule

The release binary on disk and peak RAM on the stress page both stay under **60 MB**. `./scripts/budget.sh`
fails the build when either reaches the limit, and CI runs it on Linux and macOS. The stress page is a
generated 2.6 MB document with 360k nodes and a `<style>` block, laid out and painted at 2x.

## Where it stands (2026-11-12)

| What | Now | Limit |
|---|---|---|
| Binary | 2.9 MB | 60 MB |
| Stress page, painted at 2x | 49.6 MB | 60 MB |
| Window, GitHub (Retina, `footprint`) | 37 MB idle, 48 to 54 MB peak | 60 MB |
| Window, 4 panes with GitHub, Wikipedia, HN, example.com | 31 MB idle, 45 MB peak | 60 MB |

## How the stress page got here

| Step | Peak |
|---|---|
| First DOM, `Vec` children and owned strings | 55.8 MB |
| Linked children, `u32` ids, interned names, borrowed tokens | 27.0 MB |
| Layout added (47 MB before slimming text fragments to 24 bytes) | 37.0 MB |
| Paint at 2x added | 58.3 MB |
| 28-byte DOM nodes, text and attribute values in shared buffers | 48.7 MB |
| Everything since: tables, images, Brotli, tabs, forms, JS, floats, pseudo-elements | 49.6 MB |

Everything after the node rewrite has fit in under 1 MB of growth on this page.

## How to measure

- **CLI**: every run prints peak RAM. `./scripts/budget.sh` for the official numbers.
- **Window**: `footprint <pid>`, idle and `phys_footprint_peak`, on a real window. Frame surfaces are 16 MB
  each at Retina size, and AppKit sits on top of the page.
- **Sequences**: measure several heavy pages in a row, not one. Freed memory left behind by earlier pages is
  what pushed the peak past 60 MB in #1.
- **Warm timings**: Apple Silicon clocks down while idle, so a cascade measured right after a download reads
  10 ms and 2.8 ms warm. Compare warm numbers.

## Fights it took

### The window at 74 MB

The window asked for 1280 points; macOS shrank it to fit the screen after the first frames, which rebuilt every
surface while the old ones were still on screen. The window is now fitted before it is shown. The spare
surface of the double buffer is released after a second without events. GitHub: 74 → 58 MB peak.

### Issue #1: 60 to 61 MB after a heavy page

With every other tab asleep on disk, a session that had built GitHub still peaked at 60 to 61 MB. `heap`
counted 6.8 MB of live allocations while `MALLOC_SMALL` held 19 to 25 MB dirty: freed blocks macOS malloc keeps
in its per-CPU caches. `malloc_zone_pressure_relief` changed nothing. Starting with `MallocSpaceEfficient=1`
did: 43 → 29 MB idle, 59 → 48 MB peak, timings unchanged.

libmalloc reads the variable only at process start, so `main` re-executes itself once with it set (about
10 ms). Nothing may run before that call. It is not in `man malloc`: if window memory jumps after a macOS
update, check this first.

### Frames held three times

Showing frames as a `CGImage` held each frame three times (63 MB for a near-empty page). Painting straight into
the window's `IOSurface` removed both copies. A third buffer that appeared during loading was capped: at most
two surfaces per window.

### Tabs

Each live page is 10 to 20 MB. Keeping background tabs in RAM, even compressed, would fill the headroom
quickly. Instead they sleep to disk as their original sources (GitHub 2.5 MB, Wikipedia "Cat" 1.2 MB, MDN
57 KB), capped at 256 MB total. Twelve heavy pages built in a row: 29 MB idle, 47 MB peak.

### Images

Images never exist at full size. A 4000x4000 lossy WebP drawn at 400 px peaks at 17.9 MB for the whole process
(an empty page is 16.7 MB). Progressive JPEG keeps only the coefficients the drawn size needs instead of 36 MB.

## Rule for new features

Run `./scripts/budget.sh` after any change to parsing, layout, painting or dependencies. Add a row to README's
budget log when a milestone lands, with the binary size before and after. A feature that cannot fit is
redesigned.
