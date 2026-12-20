# Building, Testing & CI/CD

> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.

---

## Prerequisites

- **Rust Toolchain:** `1.92+` supporting **Rust 2024 Edition** (`rustfmt` + `clippy` components installed).
- **Windows:** Builds cleanly on both **`x86_64-pc-windows-msvc`** and **`x86_64-pc-windows-gnu`** (ensure `windres` or `x86_64-w64-mingw32-windres` is on `PATH` for GNU resource compilation in `robocopy2rust-win32`).
- **Linux (`ubuntu-latest` CI baseline):** Install system font/GUI development headers required by `iced` (`wgpu`/`winit`/`fontconfig`) and `rfd` (`gtk3`):
  ```bash
  sudo apt-get update && sudo apt-get install -y \
    libssl-dev libfontconfig1-dev libgtk-3-dev \
    libx11-dev libxi-dev libxrandr-dev libxinerama-dev libxcursor-dev \
    libgl1-mesa-dev libglu1-mesa-dev libwayland-dev \
    libxkbcommon-dev libxkbcommon-x11-dev \
    libxcb-render0-dev libxcb-shape0-dev libxcb-xfixes0-dev
  ```
- **macOS:** Currently not supported for the time being (supported hosts: Windows `x86_64` and Linux `x86_64`).

---

## Local Build & Verification Commands

```powershell
git clone https://github.com/TitanHold/robocopy2rust.git
cd robocopy2rust

# 1. Enforce formatting
cargo fmt --all -- --check

# 2. Strict linting (warnings fail build)
cargo clippy --workspace --all-targets -- -D warnings

# 3. Run full unit + Windows real-robocopy integration test suite
cargo test --workspace

# 4. Build optimized release binaries
cargo build --workspace --release
```

### Compiler & Linker Configuration
- **Release Profile ([Cargo.toml](https://github.com/TitanHold/robocopy2rust/blob/main/Cargo.toml)):** `opt-level = 3`, `lto = "thin"`, `codegen-units = 1`, `panic = "abort"`, `strip = true`.
- **Dev Profile Optimization:** `clap`, `clap_builder`, and `clap_derive` compile at `opt-level = 2` even in debug builds for snappy CLI responsiveness.
- **Windows Stack Size ([.cargo/config.toml](https://github.com/TitanHold/robocopy2rust/blob/main/.cargo/config.toml)):** Sets a 16 MiB stack (`16777216` bytes) for both `msvc` and `gnu` Windows targets.
- **Unsafe Code Gate & Binary Hardening:** Every workspace crate except `robocopy2rust-win32` enforces `#![forbid(unsafe_code)]`, and `x86_64-pc-windows-msvc` release builds inject `RUSTFLAGS="-C link-arg=/STACK:16777216 -C control-flow-guard=on -C link-arg=/CETCOMPAT"`.

---

## Automated Test Coverage

Workspace tests pass cleanly (`cargo test --workspace`) across all 7 crates:

| Crate | Verified Behaviors |
| :--- | :--- |
| **`robocopy2rust-core`** | Path normalization (preserving `C:\` & UNC roots), `CommandLineToArgvW` backslash-doubling quoting, ordered `/MIR` + `/XF` + `/XD` formatting, batch/PowerShell script escaping (`%`/`^`/`&`/`\|`/newline neutralization), complex CLI round-trip parsing, `.rcj` drive-root unquoting & UTF-8 / UTF-16LE round-trip, conflicting switch last-wins warnings, `[KMGTP]` size token parsing, lowercase hex encoding (`encode_hex_lower`), all `0..=16` exit codes, all 8 presets passing validation cleanly, `/MT` incompatibility & nested-path validation detection, atomic `ProfileStore` CRUD + corrupt-store preservation & non-ASCII slug hashing |
| **`robocopy2rust-mcp`** | JSON-RPC `initialize` (`2024-11-05`, `capabilities.experimental.guapRollback = true`) & `tools/list` returning 9 tools, `-32003` policy refusal preceding `-32602` schema validation (`validate_against_schema`), `guap/rollback` policy matrix & round-trip restores for `robocopy2rust_profiles` (save new, overwrite, delete) and `robocopy2rust_report` (single file and `all` bundle with custody sidecar), explicit `RollbackSnapshot::non_restorable` for `robocopy2rust_run` (`#[cfg(windows)]` live test + policy rejection `-32602`), and **`mcp_dry_run_executes_real_robocopy_safely`** (Windows live `robocopy.exe /L` check confirming files are not copied) |
| **`robocopy2rust-cli`** | `Cli::try_parse_from` parsing across `gui --iced` & `build`, `assemble_job` preset loading + CLI override precedence, destructive `run --mirror` refusal when `--yes` is omitted |
| **`robocopy2rust-runner`** | Real Robocopy log-line & suffixed byte summary parsing, **`executes_real_robocopy_copy_sync_dryrun_and_mirror`** (real Windows `robocopy.exe` executing `/L` dry-run → copy exit `1` → synced exit `0` → extra exit `2` → `/MIR` purge) |
| **`robocopy2rust-report`** | Legacy log parsing (`/L` dry-run detection, summary counts) & full offline `html`/`json`/`md` bundle emission verified free of remote CDNs or external `<script src=>` |
| **`robocopy2rust-win32`** | CLI launch argument + positional `.rcj` parsing, `Win32State` preset application preserving Source/Destination paths (plus embedded `app.ico` icon & PerMonitorV2 manifest) |
| **`robocopy2rust-iced`** | Preset path preservation & destructive modal guard activation, raw command import + batch queue add/duplicate/remove actions (plus embedded `icon_32x32.rgba` window icon) |

*(Windows-only real `robocopy.exe` tests in `runner` and `mcp` are gated with `#[cfg(windows)]` so Linux CI runs cleanly.)*

---

## GitHub Actions CI, CodeQL, `cargo-deny` & Release Automation

### Continuous Integration ([.github/workflows/ci.yml](https://github.com/TitanHold/robocopy2rust/blob/main/.github/workflows/ci.yml))
Triggered on every `push` and `pull_request` to `main` (with workflow `concurrency` `cancel-in-progress: true`) across **`ubuntu-latest`** and **`windows-latest`** (alongside automated GitHub **CodeQL** security scanning on `main`):
1. `cargo fmt --all -- --check` *(gated on `ubuntu-latest`)*
2. `cargo clippy --workspace --all-targets -- -D warnings`
3. `cargo test --workspace --verbose`
4. `cargo build --workspace --release` *(runs on Linux & Windows; macOS is currently not supported for the time being)*
5. **`deny` job (`taiki-e/install-action (cargo-deny --locked check advisories bans licenses sources)`):** Enforces `deny.toml` (`check advisories bans licenses sources`) on every push and PR.
6. **CodeQL Security Scanning ([.github/workflows/codeql.yml](https://github.com/TitanHold/robocopy2rust/blob/main/.github/workflows/codeql.yml)):** Automated GitHub CodeQL static analysis covering Rust source code and GitHub Actions workflows on pushes, pull requests, and weekly schedules.

### Multi-Platform Policy G10 Release Pipeline & Distribution (`packaging/`)
- **Workflow ([.github/workflows/release.yml](https://github.com/TitanHold/robocopy2rust/blob/main/.github/workflows/release.yml)):** Governed by **GUAP Policy G10** (`YYYY.MM.DD-<h4>` UTC date + 4-character lowercase commit SHA Git tags; Cargo SemVer `YYYY.M.D+<h4>`) or manual `workflow_dispatch` with protected `release-approval` environments; packages **`x86_64-pc-windows-msvc`** (`.zip`, built with `/STACK:16777216` + CFG + `/CETCOMPAT`) and **`x86_64-unknown-linux-gnu`** (`.tar.gz`) — macOS is currently not supported for the time being, each bundling binaries, `README.md`, `LICENSE`, `NOTICE`, `CHANGELOG.md`, and `SBOM-crates.txt` (`cargo tree --workspace --locked`) alongside per-archive `.sha256` and consolidated `SHA256SUMS.txt` via `softprops/action-gh-release@v3`.
- **Published Release:** [`2026.12.15-7a69`](https://github.com/TitanHold/robocopy2rust/releases/tag/v0.1.0) is live with verified checksums and ready-to-submit **WinGet** & **Homebrew** manifests under [`packaging/`](https://github.com/TitanHold/robocopy2rust/tree/main/packaging).

---

## Contributing Invariants ([CONTRIBUTING.md](https://github.com/TitanHold/robocopy2rust/blob/main/CONTRIBUTING.md))
1. **Safety First:** Preserve Dry-Run (`/L`) workflows and explicit confirmation gates around `/MIR`, `/PURGE`, `/MOVE`, and `/MOV` across Win32 GUI, Iced GUI, CLI, and MCP.
2. **100% Pure Rust UI/Engine:** Keep all GUI rendering, parsing, validation, and report generation pure Rust (only wrapping `robocopy.exe` for transfer execution).
3. **Quoting Integrity:** Never allow trailing backslashes to escape closing double quotes (`C:\` → `"C:\\"`, non-root `C:\foo\` → `"C:\foo"`).
4. **Clean `stdout`/`stdio`:** Route `tracing` diagnostics solely to `stderr`.
