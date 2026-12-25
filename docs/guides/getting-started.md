# Getting started with puka

puka is a terminal: a window in the aethersafha compositor hosting your shell, with a second
backend for Wayland compositors (Hyprland/wlroots). This guide gets you building, running, and
contributing. Live status lives in [`../development/state.md`](../development/state.md); the plan in
[`../development/roadmap.md`](../development/roadmap.md).

## Build + run

```sh
cyrius deps                                          # resolve deps (kashi, setu, dhancha)
cyrius build src/main.cyr build/puka                 # the release binary
./build/puka                                         # a window in aethersafha, hosting $SHELL

cyrius build programs/puka_term.cyr build/puka_term  # the Wayland terminal
WAYLAND_DISPLAY=wayland-1 ./build/puka_term          # a window in a Wayland compositor
```

`$SETU_SOCKET` overrides where `puka` looks for aethersafha. With no compositor there, or with
`--demo`, it drives a *canned* byte stream through the pipeline and prints the grid — handy for
engine work. For `puka_term`, set `WAYLAND_DISPLAY` to your compositor's socket
(`ls $XDG_RUNTIME_DIR/wayland-*`).

> **⚠ Never write to `/dev/fb0`** — on a dev box it is the live Hyprland desktop
> framebuffer. puka draws into a buffer the compositor reads; it never touches `/dev/fb0`.

## Test

```sh
cyrius test          # [build].test + every tests/*.tcyr; counts are in ../development/state.md
```

The setu backend, and the release binary's loop over it, are tested through a real socket against a
compositor inside the test. The Wayland backend is tested without a compositor: its wire parser, the
resize arithmetic, the send path and the shared pixel buffer. Opening a Wayland window, presenting into
it and typing in it need a real compositor. So does seeing what either backend draws, and the GPU path
needs an AMD GPU. None of these are in the suite: run `./build/puka`, `./build/puka_term` and
`programs/gpu_win_probe.cyr` for them.

## Layout

The engine is modular; each `src/*.cyr` `include`s nothing, and the consuming program
`include`s them in dependency order (see any `programs/*.cyr` head).

- `src/parser.cyr` · `grid.cyr` · `unicode.cyr` · `terminal.cyr` — the headless VT engine (parser → grid → terminal semantics). Pure, fully unit-testable.
- `src/render/fb.cyr` — grid → RGB pixels (CPU renderer); `pixfmt.cyr` packs to XRGB8888.
- `src/platform/setu/window_setu.cyr` — the `win_*` window seam over setu, which the release binary uses; `src/platform/window.cyr` and `src/platform/wayland/*` — the same seam over the sovereign Wayland client.
- `src/platform/gpu/gpu.cyr` — the `pgpu_*` GPU seam over mabda; `src/render/atlas.cyr` — the kashi glyph atlas.
- `src/pty.cyr` — PTY + `$SHELL` spawn; `src/input.cyr` + `src/input/keymap.cyr` — keyboard → escape bytes.
- `programs/puka_term.cyr` — the Wayland terminal. `programs/{pty,fb,input}_demo.cyr`, `gpu_probe.cyr`, `gpu_win_probe.cyr` — verification programs.
- `src/main.cyr` — the release binary: the terminal over setu, falling back to the demo. Programs end with a **bare `_entry();`** (never `var r = main();`), exiting via `SYS_EXIT` — see CLAUDE.md § Key Principles.

## Contributing a change

Small bites — terminal work is large-effort (CLAUDE.md). For each change:

1. Edit the relevant module (or add one + `include` it in the consuming program/test).
2. Add conformance test cases (`tests/<area>.tcyr`) — every new escape sequence gets one.
3. `cyrius test`, `cyrius fmt`, and the **full `cyrius lint` sweep across `src/` + `programs/`** — untracked "deferred"/"later bite" comments and >120-char lines fail lint; cross-reference a roadmap/CHANGELOG entry or add `#skip-lint`.
4. Update CHANGELOG + `state.md`. Bump `VERSION` only at a release cut — **the user handles all git (commit/tag); never use `gh`.**

See [`../adr/template.md`](../adr/template.md) when a non-trivial design choice deserves an ADR.
