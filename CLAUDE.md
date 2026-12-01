# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A ZMK firmware user-config repo for the Corne-ish Zen V2 split wireless keyboard. There is no application code, test suite or linter: the repo is a keymap, a Kconfig file and build configuration. The board definition itself (`corneish_zen_left`/`corneish_zen_right`) lives upstream in ZMK, not here.

## Building

Firmware is built by GitHub Actions on every push, pull request or manual dispatch (`.github/workflows/build.yml`), which calls ZMK's reusable `build-user-config.yml`. The resulting `.uf2` files are in the run's `firmware` artifact. There is no local build setup in this repo; building locally requires a full ZMK/Zephyr toolchain (see https://zmk.dev/docs).

## Files and how they relate

- `config/corneish_zen.keymap` — devicetree keymap. Layers are switched by index (`&mo 1` = lower/NUMBER, `&mo 2` = raise/SYMBOL), so reordering or adding layers means updating those indices. Each layer has an ASCII comment diagram above its `bindings`; keep it in sync when changing bindings. The `chosen { zmk,physical-layout }` node selects the 6-column layout (a 5-column alternative is commented out). `&studio_unlock` is bound on the lower layer for ZMK Studio.
- `config/corneish_zen.conf` — Kconfig options (e.g. idle sleep timeout), applied to both halves.
- `build.yaml` — build matrix. Board names use the ZMK HWMv2 format `board//zmk`; V1 PCBs use the `@1.0.0` revision (commented out). One extra left-half build enables ZMK Studio via the `studio-rpc-usb-uart` snippet and `-DCONFIG_ZMK_STUDIO=y`.
- `config/west.yml` — pins ZMK to `v0.3`. **This revision must match the `@v0.3` ref in `.github/workflows/build.yml`**; change both together.

## Flashing notes (from README)

The left half is the central: a keymap-only change needs only the left half reflashed; a `.conf` change needs both halves.
