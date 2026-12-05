# lvgl-sys-v9

Raw Rust FFI bindings to the [LVGL v9](https://github.com/lvgl/lvgl) C library, adapted from [lvgl-sys](https://github.com/lvgl/lv_binding_rust/tree/master/lvgl-sys) for LVGL v9 and Even Realities G2 simulator usage.

> This crate is not heavily tested; use at your own risk.

## Prerequisites

- Rust toolchain (`cargo`, `rustc`)
- `libclang` (required by `bindgen`):
  - **macOS**: included with Xcode Command Line Tools (`xcode-select --install`)
  - **Ubuntu / Debian**: `sudo apt-get install libclang-dev clang`
- Initialize the vendored LVGL submodule before building:

```bash
git submodule update --init --recursive
```

## Building

Provide a directory containing your `lv_conf.h` via `DEP_LV_CONFIG_PATH`, or enable the `use-vendored-config` feature to build against the bundled `vendor/include/lv_conf.h`:

```bash
# Using the bundled lv_conf.h
cargo check --features use-vendored-config

# Run the circle example (writes circle.ppm)
cargo run --example circle --features use-vendored-config

# Or point to a custom lv_conf.h directory
DEP_LV_CONFIG_PATH=/path/to/conf-dir cargo check
```

## Cargo Features

| Feature | Description |
| --- | --- |
| `use-vendored-config` | Uses `vendor/include/lv_conf.h` when `DEP_LV_CONFIG_PATH` is unset |
| `g2` | Applies the Even Realities G2 firmware font-placeholder patch to `lv_font.c` |
| `rust_timer` | Enables Rust-backed timer shims |
| `custom_timer` | Enables custom timer shims |
