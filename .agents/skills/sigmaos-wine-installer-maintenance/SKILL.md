---
name: sigmaos-wine-installer-maintenance
description: "Maintain SigmaOS-wine-installer (system): Wine prefix setup & Windows app installer"
---

# SigmaOS-wine-installer Maintenance & Parity Skill

Use this skill whenever modifying `SigmaOS-wine-installer` code, manifests, tests, or documentation.

## 1. Current Component Status (Observed)

- **Component:** `SigmaOS-wine-installer` · **Version:** `0.1.0` · **Category:** `system` · **Maturity:** `Unspecified`
- **Primary Language:** `Rust` · **Source Files:** 1 (169 non-empty LOC) · **Dedicated Test Files:** 1
- **Rust Safety Guard (`#![forbid(unsafe_code)]`):** Yes
- **Provides:** None declared
- **Depends On:** None declared
- **Test Evidence:** See STATUS.md and local cargo/shell checks
- **Next Milestone:** Maintain test parity and close open competitor gaps

## 2. Source of Truth

- `COMPONENT.toml`: component contract (`provides`, `depends_on`), version, and maturity.
- `STATUS.md` & `wiki/`: current working status, connections, and dated roadmap.
- `tools-sigmaos.sh`: fleet interconnect hook.
- Key source files: `src/lib.rs`

## 3. Domain Rules & Open-Source OS Parity (Virtualization, Containers & App Environments)

- **Competitor Parity Benchmarks (Internal Reference Only):** Docker/Podman OCI, QEMU/KVM, Wine/Proton/Bottles, WASI/Wasmtime sandboxing, FreeBSD jails.
- **SigmaOS Core Mandates:**
  - **No Demo & No Stub:** ship real, tested code; never leave `todo!()` or dummy outputs.
  - **SigmaOS Identity Only:** never leak upstream/external project names into shipped code, comments, or UI. Maintain `GPL-3.0-or-later`.
  - **SOLID, GRASP & Systems Discipline:** Single Responsibility, Interface Segregation, Separation of Mechanism & Policy, Fail-Fast, Secure Defaults, DRY/KISS/YAGNI.
  - **Git & Security Hygiene:** single `main` branch (feature branches only for isolated tests, merged after passing), zero hardcoded secrets, no stale tags/releases.
- **Domain-Specific Rules:**
  - Enforce unprivileged execution, namespace/cgroup isolation, and least-privilege capability dropping by default.
  - Validate image/manifest digests and mount paths; reject host-root bind mounts unless explicitly requested.
  - Ensure deterministic cleanup of temporary namespaces, sockets, and overlay mounts on failure.

## 4. Known Gaps & Competitor Parity Checklist

- [ ] Add unit/integration tests for manifest validation, sandbox flags, and error-path cleanup.
- [ ] Document OCI/VM/Wine bridge compatibility in `wiki/`.

## 5. Mandatory Verification Gate

Run these checks before committing or marking any change done (never report a check as passing unless run on the final tree):

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo build
cargo test
```

When `[contract]` (`provides` or `depends_on`) changes, also run `make verify` in `SigmaOS`.
