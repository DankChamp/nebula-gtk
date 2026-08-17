# Nebula

<div align="center">

[![CI](https://github.com/DankChamp/nebula-gtk/actions/workflows/ci.yml/badge.svg)](https://github.com/DankChamp/nebula-gtk/actions/workflows/ci.yml)
[![CodeQL](https://github.com/DankChamp/nebula-gtk/actions/workflows/codeql.yml/badge.svg)](https://github.com/DankChamp/nebula-gtk/actions/workflows/codeql.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-00FF9C.svg)](https://opensource.org/licenses/MIT)
[![Rust](https://img.shields.io/badge/Rust-1.88%2B-000000?logo=rust&logoColor=white)](https://rust-lang.org)
[![GTK 4](https://img.shields.io/badge/GTK-4.14%2B-4EAA25?logo=gtk&logoColor=white)](https://gtk.org)
[![Void Linux](https://img.shields.io/badge/Void_Linux-XBPS-1c1c1c?logo=linux&logoColor=white)](https://voidlinux.org)

</div>

Nebula is a GTK/libadwaita front-end for browsing and managing Void Linux packages, using the XBPS tooling in the background.

Optionally, for systems using a Btrfs filesystem, Nebula integrates with [Waypoint](https://github.com/Letdown2491/waypoint-gtk/) (if installed and using Nebula >= 1.3.0) to automatically create system snapshots before performing a system upgrade.

## Screenshots

| ![Discover page](assets/screenshots/1-discover.png) | ![App Details](assets/screenshots/8-dependencies.png) |
| --- | --- |
| ![Tools](assets/screenshots/4-tools.png) | ![App Prefences](assets/screenshots/5-preferences.png) |

## Requirements

- A Void Linux installation
- GTK 4.14+ and libadwaita 1.4+ runtimes
- Rust 1.88.0 or newer (tested with 1.88.0)
- DBus
- Polkit

## Quick Start

```sh
cargo run --bin nebula-gtk
```

## Production Build

```sh
cargo build --release --bin nebula-gtk
```

The optimized binary is written to `target/release/nebula-gtk`. Use `cargo run --release nebula-gtk` if you want to execute the release build directly after compiling.

## System Install

```sh
sudo ./setup.sh install
```

The helper script builds the release binary, installs it into `/usr/libexec`, registers the desktop entry, and copies the icon set into the standard `hicolor` theme directories. Use `sudo ./setup.sh uninstall` to remove those assets.

## Category Data

- Clone `void-linux/void-packages` into `vendor/void-packages` to supply package metadata.
- Regenerate the curated suggestions file when the repository changes:

  ```sh
  SKIP_GRESOURCE=1 cargo run --bin category_harvest
  ```

- Hand edits live in `data/category_overrides.toml`; the generated dataset is saved to `data/generated/category_suggestions.json`.

---

## Contributing

PRs welcome! Please:

1. Fork the repo & create a feature branch
2. Run `cargo fmt --all -- --check && cargo clippy --all-targets -- -D warnings && cargo test` locally
3. Follow the existing code style
4. Add tests for new functionality
5. Open a PR with a clear description

---

## License

MIT License — see [LICENSE](LICENSE) for details.
