# puka — Roadmap

> The release plan from here to v1.0. What shipped is in [`CHANGELOG.md`](../../CHANGELOG.md), current
> state is in [`state.md`](state.md), and the architecture is in
> [`../architecture/overview.md`](../architecture/overview.md).

## Shape

puka is built **app-first, engine-extracted-later** (ADR-0002). The terminal ships as a binary. Once the
phase-2 command center becomes a second consumer, the engine (parser + grid + terminal state) extracts to
a Sanskrit-named substrate library. Don't pre-extract.

**v1.0 is one binary** ([ADR-0005](../adr/0005-v1-ships-on-setu-with-gpu-cells.md),
[ADR-0006](../adr/0006-one-window-through-cylander.md)): built from `src/main.cyr`, a window of cylander's in the
aethersafha compositor on agnos and Linux, and on a Wayland desktop.

Terminal work is large, so each release below is one small bite, verified before the next. A release
that needs something from another repo is marked ⛔ and moves if that lands late. It does not hold up the
releases after it.

## v1.0 criteria

- [ ] **Conformance** — a curated vttest / `ctlseqs` corpus runs in CI: cursor, ED/EL, SGR, scroll regions, modes, charsets, alt-screen.
- [ ] **A daily-drivable terminal on setu**, on Linux and agnos: a resizable window hosting a shell, correct colour, glyphs and cursor, and full-screen programs working.
- [ ] **GPU-rendered cells** via `mabda` on Linux (AMD GFX9), with `fb.cyr` as the fallback wherever the GPU path is unavailable, which includes agnos today.
- [ ] **Public engine API frozen** — the parser, grid and terminal-state surface is documented and tested.
- [ ] **Tests and fuzzing** — the VT parser, puka's untrusted-input boundary, is fuzzed. The compositor's wire is cylander's.
- [ ] **Benchmarks** in `docs/benchmarks.md`: parser throughput and frame cost, CPU and GPU.
- [ ] **A full line-by-line security audit** filed in `docs/audit/`, immediately before 1.0.0.
- [ ] **CHANGELOG** complete from v0.1.0 onward.

## Needed from other repos

| need | owner | status | gates |
|---|---|---|---|
| A signal from a key, for the program that runs in a terminal on agnos | agnos | nothing exists. `kill #16` reaches one process or its whole tree, and with that the shell. puka refuses Ctrl+C and Ctrl+Z until then | Ctrl+C, Ctrl+Z |
| An end of file on a channel that stays open | agnos | nothing exists short of closing the channel. puka refuses Ctrl+D until then | Ctrl+D |
| A shell on agnos that draws its prompt again | agnoshi | agnsh gets whole lines and hears of no key, so after a cleared screen there would be no prompt. puka refuses Ctrl+L until then | Ctrl+L |
| A partial frame then EOF reads as idle forever (audit A-18) | setu | found 2026-11-06, unfixed at 0.9.2 | next setu pin |
| `cyrius distlib` hides a bundle's leaves behind a named dep's requires block | cyrius | not filed, still so at 6.7.24; worked around with `--no-default-features` | nothing |

## 0.7.x — Hardening, and one window

| version | ships |
|---|---|
| **0.7.3** | **P(-1) sweep:** full code audit, security repairs, refactor and optimization. Headless tests and fuzzing for the Wayland wire parser, the last untested boundary. |
| **0.7.4** | **cyrius 6.7.24 and the latest dependencies.** The agnos terminal size, and the characters past CP437 that kashi can draw now. |
| **0.7.5** | **One window through cylander**, on both desktops, and the console edges retired. |
| **0.7.6** | **The release has the program for AGNOS** beside the one for Linux. |

The P(-1) sweep that CLAUDE.md requires before each minor runs at the end of each line. The one before 0.8.0 is
[`../audit/2026-12-31-audit.md`](../audit/2026-12-31-audit.md).

## 0.8.x — The keys, conformance and the pointer

| version | ships |
|---|---|
| **0.8.0** | **The keys with Ctrl on aethersafha**, and Ctrl+U and Ctrl+W in the line that puka edits itself on agnos. |
| **0.8.1** | **A reply path, then DA and DSR:** the engine has no way to answer the host yet. `CSI c`, `CSI > c`, `CSI 5 n` and `CSI 6 n`, so programs that probe the terminal stop waiting on a timeout. |
| **0.8.2** | **Charsets and origin mode:** `ESC (` / `ESC )`, SI/SO, DEC Special Graphics, and the DECOM edge cases. |
| **0.8.3** | **The conformance corpus in CI:** vttest-derived fixtures with expected grid state, compared against a real terminal as `tests/vt_semantics.tcyr` was. Every later feature adds its cases here. |
| **0.8.4** | **Mouse reporting:** map setu's pointer motion and buttons (already on the wire), modes 1000/1002/1003 and SGR 1006, and the wheel to applications on the alt screen. |
| **0.8.5** | **Graphemes and paste:** grapheme clustering (combining marks, ZWJ), the bracketed-paste edge cases, and a write queue to the PTY so a large paste cannot be refused part-way. |
| **0.8.6** | **Keyboard:** CapsLock and non-US keymaps. |
| **0.8.7** | **Selection and clipboard.** cylander has the clipboard of both desktops. Ctrl+Shift+C and Ctrl+Shift+V copy and paste from then on; until then they are Ctrl+C and Ctrl+V. |
| **0.8.8** | **Window titles** (OSC 0 / 2). No other repo blocks them any more: cylander's `cyl_set_title` works on aethersafha too. What is left is here. The parser has the text already, and `term_feed` passes it over. aethersafha shows it behind its own name for the program. |

## 0.9.x — GPU cells and the freeze

The blocker this used to cite, mabda's 64 KiB `va_map` bug, was fixed in mabda 3.4.2. What remains is the
work. The design is a single full-screen pass reading the grid as a storage buffer and the atlas as a
texture, into a render target. `src/render/atlas.cyr` and the `pgpu_*` seam already exist; no entry point
includes the seam yet. ⚠ The atlas packs CP437's 256 cells only. The dashes, curly quotes, arrows and marks that
`fb.cyr` draws are kashi's cells 0x100 to 0x12D, so 0.9.1's pixel comparison needs them added.

| version | ships |
|---|---|
| **0.9.0** | **Declare mabda:** the restore conditions in `docs/architecture/001-dependencies.md`, including the `color_rgb` collision with `src/terminal.cyr`. The seam builds in an entry point, and agnos still builds, failing closed to the CPU. |
| **0.9.1** | **The GPU cell pass,** proved on a synthetic grid with readback pixel-compared against `fb.cyr`. |
| **0.9.2** | **GPU in the terminal:** into setu's present buffer, with damage, resize, runtime selection and the CPU fallback. |
| **0.9.3** | **Engine API freeze:** the public surface documented and tested, and the docs step of `cyrius audit` passing. |
| **0.9.4** | **Benchmarks and docs:** `docs/benchmarks.md`, the getting-started guide and `docs/examples/`. |

## 1.0.0

A full line-by-line P(-1), not a delta. Then every criterion above is checked against the tree, and the
release is tagged.

## After 1.0

- **Engine extraction** (ADR-0002), when the command center arrives as a second consumer.
- **Wide and vector glyphs** through `rekha` + `sadish`. `kashi` has no wide glyph, so a width-2 cell paints its background and nothing else.
- **Zero-copy GPU present**, once `mabda` has a public export path for it.
- **A bare-framebuffer agnos console**, with no compositor.
- **The v3 command center** (separate repo): a multi-pane worktree agent surface, one puka per pane, each running `thoth`. A downstream consumer of the extracted engine.

## Out of scope for v1.0

- **X11 / macOS / Windows window backends.** Cyrius builds macOS programs, and the engine compiles for macOS at 6.7.24. A terminal there still needs a way to open a window, which the stdlib does not have, and a PTY in `src/pty.cyr`.
- **Sixel / Kitty / iTerm2 image protocols.**
- **Ligatures and complex text shaping.** They need `rekha` vector fonts.
- **Tabs, splits and a config UI inside puka.** Multiplexing belongs to the command center.
