# zmk-config-corne

Personal ZMK config for a wireless Corne with `nice_nano_v2` controllers.

## Layouts

- `orca-linux` (default): Linux-first 4-layer layout inspired by the Keychron QMK Orca layout.
- `original-custom`: previous custom 3-layer layout.

Layout sources live in `config/layouts/`. The active keymap is `config/corne.keymap`.

## Builds

- Push/PR builds use the active `config/corne.keymap` via `.github/workflows/build.yml`.
- Manual selectable builds: run the **Build Corne firmware (select layout)** workflow in GitHub Actions and choose `orca-linux` or `original-custom`.

Miryoku builds are kept separately in [`cocodes/miryoku_zmk`](https://github.com/cocodes/miryoku_zmk) because Miryoku is generated from its own workflow/config.
