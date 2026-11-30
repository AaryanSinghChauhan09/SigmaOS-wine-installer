# SigmaOS-wine-installer

Wine prefix setup & Windows app installer

- **Category:** Utilities
- **Engine:** wine_installer
- **Language:** Rust

## Build & Test

```sh
cargo build
cargo test
```

Part of the SigmaOS multi-repository component ecosystem.

## Commands

`sigmaos-wine-installer` — Wine installation helper.

- `install/update/remove/configure`
- State persists under `$XDG_STATE_HOME/sigmaos/` or `$XDG_CONFIG_HOME/sigmaos/`.
