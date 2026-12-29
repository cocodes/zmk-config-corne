# Orca-style Linux layout for Corne

Target: a 42-key Corne with nice!nano v2 controllers. Firmware is ZMK v0.3.0,
pinned in `config/west.yml` and the GitHub build workflow so the existing
board/shield names and build automation stay compatible and reproducible.
`build.yaml` builds left, right, and optional settings-reset firmware.

This layout uses the Keychron Orca Echo international-edition typing area,
navigation arrows, top-row symbols, and right-hand number pad as references.
It is an adaptation for the Corne's six thumb keys, not a copy of every Orca
layer. It uses dedicated modifiers rather than home-row hold-taps.

Reference: https://www.keychron.com/pages/keychron-orca-echo-pre-launch

## Base

All diagrams are viewed from above, with thumb keys written left to right.

```text
Esc   Q   W   E   R   T       Y   U   I   O   P   Bksp
Tab   A   S   D   F   G       H   J   K   L   ;   Enter
Shift Z   X   C   V   B       N   M   ,   .   /   -
          Ctrl Fn2 Fn1       Space Super Alt
```

Super is the Linux Windows/logo key. Shortcuts follow the host applications:
Ctrl+C/V/Z, Ctrl+Shift+C/V in most terminals, Alt+Tab, and desktop Super shortcuts.
The map assumes a US English host layout for the displayed symbols. Shift is
ordinary held Shift; there are no hidden tap/hold modifiers or typing combos.

## Fn1: navigation and numbers

Hold Fn1. A dot means transparent: use the next active lower layer's binding.
With only Fn1 held, that is the base layer.

```text
 .    .    .    Up    .    .       .   7   8   9   .   Delete
 .    .   Left Down Right .       .   4   5   6   .     .
 .    .   Home PgDn PgUp End      .   1   2   3   .     .
                 .   .   .       0   .   .
```

E/S/D/F arrows and the UIO/JKL/M-comma-period number grid follow the Orca
international diagram. Zero on Space and the page/navigation keys are Corne
adaptations. Ctrl+arrows moves by words; Shift+arrows selects text.

## Fn2: symbols

Hold Fn2. The top-row symbols follow the Orca international diagram; the other
positions are coding-friendly adaptations.

```text
 `    !   @   #   $   %       ^   &   *   (   )   Delete
 .    \   |   <   >   =       +   -   _   [   ]     .
 .    '   "   .   .   .       .   .   .   {   }     ~
          .   .   .           .   .   .
```

## Utility: Fn1 + Fn2

Hold both layer keys with the left thumb. Release either to leave Utility.
A dash below means disabled; the thumbs retain Ctrl, Fn2, Fn1, Space, Super,
and Alt.

```text
 F1    F2    F3    F4    F5    F6      F7    F8    F9   F10   F11   F12
 -     BT1   BT2   BT3   BT4   BT5     Prev  Play  Next Mute  Vol-  Vol+
 Boot  -     USB   BLE   PwrOn PwrOff   -     -     -    -     -    BTclear
                Ctrl  Fn2  Fn1       Space Super Alt
```

- BT1–BT5 select ZMK Bluetooth profiles 0–4.
- BTclear removes the pairing on the **currently selected** profile. Remove
  the old host pairing and pair again after using it.
- USB/BLE selects the output transport.
- Boot enters the bootloader. The physical reset button is also available on
  each half; use it when flashing the right half independently.
- PwrOn/PwrOff controls external power, including the OLED supply on typical
  Corne wiring. Turn it back on if the display goes blank.

## Build on GitHub

Local checks passed for all four 42-key layers, behavior argument counts,
keycode preprocessing, and isolated devicetree compilation against ZMK v0.3.0.
These are syntax/configuration checks, not a full board firmware build. A
successful GitHub Actions build is still required to produce flashable UF2s.

After committing and pushing these files to `cocodes/zmk-config-corne`:

1. Open the repository's **Actions** tab.
2. Open the build workflow and run it on the branch containing this layout
   (pushes also trigger it).
3. Wait for all build jobs to pass. Download and unzip the `firmware` artifact
   from the run summary.
4. Identify the UF2 containing `corne_left` and the one containing `corne_right`.
   Do not use the `settings_reset` image for normal flashing.

The existing draw-keymaps workflow also regenerates the SVG when the keymap
is pushed. `keymap-drawer/corne.svg` is a visual reference for all four layers.

## Flash

1. Connect the left half with a USB data cable.
2. Quickly double-tap that half's reset button. A bootloader USB drive should
   appear, commonly named `NICENANO`.
3. Copy the **left** UF2 onto it. The half should reboot automatically.
4. Repeat on the right half with the **right** UF2.
5. Power both halves on. Use the left half for the host USB connection or pair
   the left half over Bluetooth.

Routine keymap updates do not require resetting Bluetooth settings. If the
halves will not reconnect after compatible firmware is installed on both,
follow ZMK's split troubleshooting/settings-reset procedure: flash the reset
image to each half, then reflash each matching normal image. This clears saved
pairings; remove the old keyboard pairing from Linux and pair again.

No Corne keymap can reproduce the Orca's physical trackball, wheel, scroll pads,
or extra keys. When switching, reproduce this shared layout on the Orca using
its supported remapping tools and assign its extra keys afterward.
