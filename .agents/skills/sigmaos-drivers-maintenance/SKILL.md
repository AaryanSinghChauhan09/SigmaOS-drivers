---
name: sigmaos-drivers-maintenance
description: "Maintain SigmaOS-drivers (system): Detect & install proprietary drivers"
---

# SigmaOS-drivers Maintenance & Parity Skill

Use this skill whenever modifying `SigmaOS-drivers` code, manifests, tests, or documentation.

## 1. Current Component Status (Observed)

- **Component:** `SigmaOS-drivers` · **Version:** `0.1.0` · **Category:** `system` · **Maturity:** `Implemented`
- **Primary Language:** `Rust` · **Source Files:** 6 (456 non-empty LOC) · **Dedicated Test Files:** 1
- **Rust Safety Guard (`#![forbid(unsafe_code)]`):** Yes
- **Provides:** `block-drivers`, `display-fallback-drivers`, `serial-console-drivers`
- **Depends On:** `SigmaOS-system`
- **Test Evidence:** cargo test --offline: 5 tests pass; real driver core — Device model, Driver trait w/ compatible matching, DriverManager probe/bind/unbind + sysfs device tree
- **Next Milestone:** Hardware and runtime integration

## 2. Source of Truth

- `COMPONENT.toml`: component contract (`provides`, `depends_on`), version, and maturity.
- `STATUS.md` & `wiki/`: current working status, connections, and dated roadmap.
- `tools-sigmaos.sh`: fleet interconnect hook.
- Key source files: `src/drivers/device.rs`, `src/drivers/driver.rs`, `src/drivers/manager.rs`, `src/drivers/mod.rs`, `src/lib.rs`, `src/main.rs`

## 3. Domain Rules & Open-Source OS Parity (Kernel, Bootloader & Hardware Abstraction)

- **Competitor Parity Benchmarks (Internal Reference Only):** Arch/Linux LTS & hardened kernels, FreeBSD/OpenBSD kernel isolation, Redox/seL4 capability microkernel & Tock capsule patterns, systemd-boot/GRUB/Limine.
- **SigmaOS Core Mandates:**
  - **No Demo & No Stub:** ship real, tested code; never leave `todo!()` or dummy outputs.
  - **SigmaOS Identity Only:** never leak upstream/external project names into shipped code, comments, or UI. Maintain `GPL-3.0-or-later`.
  - **SOLID, GRASP & Systems Discipline:** Single Responsibility, Interface Segregation, Separation of Mechanism & Policy, Fail-Fast, Secure Defaults, DRY/KISS/YAGNI.
  - **Git & Security Hygiene:** single `main` branch (feature branches only for isolated tests, merged after passing), zero hardcoded secrets, no stale tags/releases.
- **Domain-Specific Rules:**
  - Enforce strict memory discipline, deterministic error handling, and explicit hardware/ABI boundaries.
  - Keep kernel/boot configuration declarative and swappable across Linux LTS/hardened and BSD-track targets.
  - Validate boot parameters, partition UUIDs, and firmware paths fail-fast before mutating boot state.
  - Never hardcode host-specific device paths or weaken Secure Boot / signature verification defaults.

## 4. Known Gaps & Competitor Parity Checklist

- [ ] Verify swappable kernel/bootloader contract in `COMPONENT.toml` and `tools-sigmaos.sh`.
- [ ] Add deterministic parser/config validation tests (including malformed boot entries and failure paths).
- [ ] Document hardware/QEMU boot verification evidence in `STATUS.md` and `wiki/`.

## 5. Mandatory Verification Gate

Run these checks before committing or marking any change done (never report a check as passing unless run on the final tree):

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo build
cargo test
```

When `[contract]` (`provides` or `depends_on`) changes, also run `make verify` in `SigmaOS`.
