# Halcyon Elora — ZMK Firmware

[![Latest Release](https://img.shields.io/github/v/release/flaticols/elora)](https://github.com/flaticols/elora/releases/latest)

ZMK config for a [splitkb Halcyon Elora](https://splitkb.com/products/halcyon-elora) rev2
with Halcyon wireless controllers, coin-cell batteries and the Halcyon dongle. Built on
[splitkb/zmk-halcyon-config](https://github.com/splitkb/zmk-halcyon-config). Optimized
for macOS with Neovim and the Rex terminal.

The QMK firmware for the wired RP2040 controller is in the history before the switch to ZMK.

## Hardware

| Part | Firmware | Role |
|------|----------|------|
| Dongle | `elora_dongle.uf2` | Central — USB to the Mac, holds the keymap, runs ZMK Studio |
| Left half | `elora_left.uf2` | Peripheral, coin cell |
| Right half | `elora_right.uf2` | Peripheral, coin cell |

No Halcyon modules or soldered encoders are fitted.

## Thumbs and Modifiers

No letter key doubles as a modifier. Modifiers sit on their own keys, and the Nav layer
adds one-shot modifiers for combinations.

| Key | Location | Action |
|-----|----------|--------|
| Fn | Outer left thumb | Hold: Fn layer |
| Num | Second left thumb | Hold: Num layer |
| Enter | Middle left thumb | Enter |
| Ctrl | Fourth left thumb | Control |
| Nav | Inner left thumb | Hold: Nav layer |
| Opt | Left inner key, next to B | Option |
| Hyper | Right inner key, next to N | Tap: one-shot Cmd+Ctrl+Opt+Shift. Hold: Hyper |
| Backspace / Symbols | Inner right thumb | Tap: Backspace. Hold: Symbols layer |
| Space | Second right thumb | Space |
| Cmd | Middle right thumb | Command |
| Ctrl+Opt | Fourth right thumb | Control+Option |
| Caps Word | Outer right thumb | Toggle Caps Word |

Esc and Tab are plain keys. Backspace is the only key that decides between tap and
hold: it holds after another key goes down, and a second press within 300 ms of the
first repeats Backspace instead.

**One-shot modifiers.** Hold Nav and tap A, S, D or F to arm Ctrl, Opt, Cmd or Shift
for the next key. Taps stack, so A then D arms Ctrl+Cmd. Release Nav before the key
you want modified, or keep Nav held to modify an arrow (Nav + D, then L, gives Cmd+→).
An armed modifier releases after 3 s. Hyper's tap works the same way.

## Layout

The diagrams are Sketch exports. Dots fall through to the layer below. Crosses disable a key.

![Layer 0 — QWERTY](docs/layout/layer-0-qwerty.png)

![Layer 1 — Nav](docs/layout/layer-1-nav.png)

Hold Backspace for Symbols v2. The home row mirrors `{}`, `[]`, `()` and `<>` across
the split. Type `:=`, `->`, `=>` and `!=` with alternating hands.

![Layer 2 - Symbols v2](docs/layout/layer-2-symbols.png)

![Layer 3 — Num](docs/layout/layer-3-num.png)

![Layer 4 — Fn](docs/layout/layer-4-fn.png)

- **Boot** puts the half it sits on into the bootloader. The dongle has no key; double-tap
  its reset button.
- **BT 0–4**, **BT clr** and **Output** control the dongle's connection to the host.
- **Unlock** unlocks [ZMK Studio](https://zmk.studio) on the dongle.
- **Globe** is the raw macOS Globe/Fn key for emoji, dictation and manual chords.

## Build

GitHub Actions builds every target in `build.yaml` on each push. Pushes to `latest`
also create a release with all `.uf2` files; the version bump follows the commit message
(`feat` = minor, `breaking` = major, otherwise patch).

Build locally with Apple `container`:

```nu
nu scripts/build.nu
```

The `.uf2` files land in `firmware/`. The first run downloads the ZMK and Zephyr sources
into `.zmk-workspace/`; later runs reuse it.

## Flash

Double-tap a controller's reset button to mount it as `HALCYON`, then copy the `.uf2`
onto it.

**First flash, or after changing controllers or adding the dongle:**

1. Flash `settings_reset_dongle.uf2` to the dongle and `settings_reset_wireless.uf2` to
   each half.
2. Flash `elora_dongle.uf2`, `elora_left.uf2` and `elora_right.uf2`.
3. Press the reset button on each half once after flashing; skipping it drains the coin
   cell much faster.

**Keymap changes** only need `elora_dongle.uf2`. Edits made in ZMK Studio are stored on
the dongle and override the compiled keymap until you choose *Restore Stock Settings* in
Studio.
