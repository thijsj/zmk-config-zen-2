# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A ZMK firmware user-config repo for the Corne-ish Zen V2 split wireless keyboard. There is no application code, test suite or linter: the repo is a keymap, a Kconfig file and build configuration. The board definition itself (`corneish_zen_left`/`corneish_zen_right`) lives upstream in ZMK, not here.

## Building

Firmware is built by GitHub Actions on every push, pull request or manual dispatch (`.github/workflows/build.yml`), which calls ZMK's reusable `build-user-config.yml`. The resulting `.uf2` files are in the run's `firmware` artifact. To test a build locally, run the same steps in the CI container (`zmkfirmware/zmk-build-arm:stable`) in a scratch workspace that contains a copy of `config/`:

```
west init -l config && west update --fetch-opt=--filter=tree:0
west build -p -s zmk/app -d build/left -b corneish_zen_v2_left -- -DZMK_CONFIG=$PWD/config
```

Use `-b corneish_zen_v2_right` for the right half, and add `-S studio-rpc-usb-uart` plus `-DCONFIG_ZMK_STUDIO=y` for the Studio build.

## Files and how they relate

- `config/corneish_zen.keymap` — devicetree keymap, ported from a 36-key ZSA Moonlander (Oryx) layout. It selects the 5-column physical layout (`&foostan_corne_5col_layout`), so every layer has exactly 36 bindings (3x10 + 6 thumbs); the outer columns of the PCB are unused. Layers are referenced by the `#define`d names (BASE, SYM, NUM, SYS, FN, NAV); their order must match those numbers. Each layer has an ASCII comment diagram above its `bindings`; keep it in sync. Custom behaviors (one shared hold-tap `ht`, tap-dances, macros) are defined at the top of the file. Bluetooth, output selection, `&studio_unlock` and `&bootloader` live on the SYSTEM layer.
- `config/corneish_zen.conf` — Kconfig options (e.g. idle sleep timeout), applied to both halves.
- `build.yaml` — build matrix. Board names must match the pinned ZMK revision: v0.3 uses the old names `corneish_zen_v2_left`/`_right` (the HWMv2 `board//zmk` format only works from later ZMK versions). V1 PCB builds are commented out. One extra left-half build enables ZMK Studio via the `studio-rpc-usb-uart` snippet and `-DCONFIG_ZMK_STUDIO=y`.
- `config/west.yml` — pins ZMK to `v0.3`. **This revision must match the `@v0.3` ref in `.github/workflows/build.yml`**; change both together.

## Flashing notes (from README)

The left half is the central: a keymap-only change needs only the left half reflashed; a `.conf` change needs both halves.
