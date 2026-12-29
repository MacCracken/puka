# 0006 — One window, through cylander

**Status**: Accepted
**Date**: 2026-12-29

## Context

puka had two window backends behind one set of `win_*` names: setu for aethersafha, in the release binary, and a Wayland
client of its own, in a program beside it. They had grown apart. Only the Wayland one knew Ctrl, only the setu one had the
wheel, neither repeated a held key, and on aethersafha Shift did nothing, so no capital could be typed. Each fix would have
been made twice, and thoth, jalwa and cyrius-doom each had a pair of their own.

[cylander](https://github.com/MacCracken/cylander) is that pair once, as a library: one window on either desktop, with the
same events, sizes and pixels, and no libwayland.

## Decision

**puka's window is cylander's, and one binary runs on both desktops.** The `win_*` seam, the Wayland client and the setu
backend are removed. `src/window.cyr` is what a terminal adds: the grid that fits the window, the rows that changed, what a
key and the wheel do.

[ADR-0005](0005-v1-ships-on-setu-with-gpu-cells.md) stands but for one sentence: Wayland is no longer a second backend that
gates nothing. It is in the release binary and is tested with it.

## Consequences

- **Positive** — a terminal on Hyprland is `build/puka`. Shift, the function keys and a held key work on aethersafha. The
  Wayland wire is no longer parsed here, and cylander tests that boundary on x86_64 and aarch64.
- **Negative** — a fault in the window is fixed in cylander and reaches puka with its next tag. The binary carries both
  desktops everywhere.
- **Neutral** — a bare AGNOS console, or macOS, would be a half of cylander's and not a backend here.

## Alternatives considered

- **Keep the seam and put cylander behind it.** The seam had one mask of events and one key at a time, which cylander's
  queue replaces. It would have been a layer with one implementation.
- **Move only the Wayland half.** The two would have gone on growing apart.
