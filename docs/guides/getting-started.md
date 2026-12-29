# Getting started with puka

puka is a terminal: a window hosting your shell, in the aethersafha compositor or on a Wayland
desktop (tried on Hyprland). This guide gets you building, running, and
contributing. Live status lives in [`../development/state.md`](../development/state.md); the plan in
[`../development/roadmap.md`](../development/roadmap.md).

## Build + run

```sh
cyrius deps                                          # resolve the deps
cyrius build src/main.cyr build/puka                 # the release binary
./build/puka                                         # a window hosting $SHELL
```

On Linux the window opens on Wayland (`$WAYLAND_DISPLAY`), or in aethersafha where `$SETU_SOCKET` names its
socket. With neither, or with `--demo`, puka drives a *canned* byte stream through the pipeline and prints the
grid — handy for engine work.

> **⚠ Never write to `/dev/fb0`** — on a dev box it is the live Hyprland desktop
> framebuffer. puka draws into a buffer the compositor reads; it never touches `/dev/fb0`.

## Test

```sh
cyrius test          # [build].test + every tests/*.tcyr; counts are in ../development/state.md
```

The window, and the release binary's loop over it, are tested through a real setu socket against a
compositor inside the test. cylander tests the Wayland half, against desktops of its own. Seeing what puka
draws needs a real desktop: run `./build/puka` on one, or on a headless Hyprland (thoth's
`scripts/gui-live.sh` starts one from an SSH session). The GPU path needs an AMD GPU:
`programs/gpu_win_probe.cyr`.

## Layout

The engine is modular; each `src/*.cyr` `include`s nothing, and the consuming program
`include`s them in dependency order (see any `programs/*.cyr` head).

- `src/parser.cyr` · `grid.cyr` · `unicode.cyr` · `terminal.cyr` — the headless VT engine (parser → grid → terminal semantics). Pure, fully unit-testable.
- `src/render/fb.cyr` — grid → RGB pixels (CPU renderer); `pixfmt.cyr` packs to XRGB8888.
- `src/window.cyr` — puka's side of cylander's window: sizes in cells, the rows that changed, keys, the wheel. `src/ui.cyr` — the dhancha tree the grid is drawn through.
- `src/platform/gpu/gpu.cyr` — the `pgpu_*` GPU seam over mabda; `src/render/atlas.cyr` — the kashi glyph atlas.
- `src/pty.cyr` — PTY + `$SHELL` spawn; `src/input.cyr` + `src/input/keymap.cyr` — keyboard → escape bytes.
- `programs/{pty,fb,input}_demo.cyr`, `gpu_probe.cyr`, `gpu_win_probe.cyr` — verification programs.
- `src/main.cyr` — the release binary: the terminal, falling back to the demo. Programs end with a **bare `_entry();`** (never `var r = main();`), exiting via `SYS_EXIT` — see CLAUDE.md § Key Principles.

## Contributing a change

Small bites — terminal work is large-effort (CLAUDE.md). For each change:

1. Edit the relevant module (or add one + `include` it in the consuming program/test).
2. Add conformance test cases (`tests/<area>.tcyr`) — every new escape sequence gets one.
3. `cyrius test`, `cyrius fmt`, and the **full `cyrius lint` sweep across `src/` + `programs/`** — untracked "deferred"/"later bite" comments and >120-char lines fail lint; cross-reference a roadmap/CHANGELOG entry or add `#skip-lint`.
4. Update CHANGELOG + `state.md`. Bump `VERSION` only at a release cut — **the user handles all git (commit/tag); never use `gh`.**

See [`../adr/template.md`](../adr/template.md) when a non-trivial design choice deserves an ADR.
