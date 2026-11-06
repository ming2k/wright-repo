# Wright Plan: unframed

A Wright (source-based, sandboxed package manager) build plan for **unframed**
(`ufm`) — an ultra-fast, modern, Wayland-native image viewer written in Rust,
powered by the **Optics** graphics stack (`iris` + `flux` + `lens`).

- Source repository: <https://github.com/ming2k/unframed>
- Upstream release: `v0.0.1` (single commit, the only tagged/branched release)
- License: MIT
- Written for: wright `v5.8.5`

---

## 1. Goal & Scope

### What this plan does
- Fetches the published `unframed v0.0.1` source from GitHub.
- Builds **four binaries** with `cargo build --release` inside the wright
  sandbox, against the system-installed Optics (`iris`/`flux`/`lens` C
  libraries + installed pkg-config files):

  | Binary               | Source file            | Role                                  |
  | :------------------- | :--------------------- | :------------------------------------ |
  | `ufm`                | `src/main.rs`          | Primary image viewer (default-run)    |
  | `unframed`           | `src/bin/unframed.rs`  | Alias binary                          |
  | `ufm-msg`            | `src/bin/ufm_msg.rs`   | IPC client over the unix socket       |
  | `unframed-msg`       | `src/bin/unframed_msg.rs` | Alias IPC client                   |

- Stages the binaries plus the desktop entry + default config.
- Declares the exact link/runtime dependency set on the Optics outputs so
  `wright` tracks the ABI graph correctly (a future `optics` bump rebuilds
  `unframed` through the link-dependency edge).

### What this plan does NOT do
- Does **not** build `optics` itself — `optics` is already deployed
  (`optics:* 0.0.66-1`) and is a separate plan.
- Does **not** build `cargo`/`rust` — they are provided by `rust-bin` plans on
  the host (`rust-bin 1.99.1`, `rustc` and `cargo` at `/home/ming/.cargo/bin`).
- Does **not** bundle the `docs/` tree into the package — the repo documents
  are dev/tutorial material; the packaged artifact is binary + integration
  assets only.

---

## 2. Context & Existing Substrate (verified on this machine)

| Capability | State on this machine |
| :--- | :--- |
| `wright` | `/usr/bin/wright`, `v5.8.5`; config `/etc/wright/wright.toml` (`max_cpus = 14`) |
| Plan store | `/var/lib/wright/plans` (git repo, 595 plans, targets: `appstream:appstream`, `desktop-file-utils:desktop-file-utils`) |
| `rust-bin` | `1.99.1-1-x86_64` deployed; `rustc`/`cargo` available |
| Optics | `optics:flux`, `optics:iris`, `optics:lens`, `optics:glyph`, `optics:prism`, `optics:vista`, `optics:transit` — all `0.0.66-1-x86_64` deployed |
| System headers/pc | `/usr/include/flux`, `/usr/include/iris`, `/usr/include/lens`, `/usr/lib{,64}/pkgconfig/{iris,flux,lens}.pc` |
| Wayland/Vulkan runtime | `WAYLAND_DISPLAY=wayland-0` set, Vulkan ICDs present (intel / lvp), `libxkbcommon` present |

### Why only 6 of 7 Optics outputs are needed
`unframed` links exactly `iris` + `flux` + `lens` (see `Cargo.toml` and
`Cargo.lock` for `iris 0.0.66`). The remaining outputs (`glyph` lens depends
on it, `prism`, `vista`, `transit`) exist in the deployment but are **not**
declared as dependencies of this plan: `unframed` is a Cargo/`-sys` consumer
and never links `prism`/`vista`/`transit` directly.

---

## 3. Version Pinning & Source

Pinned against the upstream release **as published today**:

```
version = "0.0.1"
release = 1
url     = "https://github.com/ming2k/unframed"
[[sources]]
type = "http"
url  = "https://github.com/ming2k/unframed/archive/refs/tags/v${VERSION}.tar.gz"
sha256 = "SKIP"
extract_to = "source"
```

Notes:
- The tar.gz archive is GitHub-generated (`GitHub-generated file`), so its
  checksum is not stable across regenerations → keep `sha256 = "SKIP"` like
  the existing `optics/plan.toml`. The `wright build --checksum` command is
  available if a pin is wanted later.
- All internal dependencies (`iris`, `flux`, `lens` at `0.0.66`) are resolved
  from the repo's committed `Cargo.lock`; the upstream tag repository is
  guaranteed to carry the matching tag: `refs/tags/v0.0.66` exists
  (`c5ac9943…`) and coincides exactly with the `HEAD` of the optics repo.

---

## 4. Dependencies

```toml
build_deps = [
    "cargo", "rustc",            # host toolchain; rust-bin supplies both
    "pkgconf",                   # rust-bindgen generated -sys crates locate
                                 #   /usr/include/iris, /usr/include/lens
                                 #   via pkg-config
    "wayland-protocols",         # xdg-shell headers if the -sys crate needs them
    "vulkan-headers",            # Vulkan headers for the -sys crates
]
link_deps = [
    "optics:iris",
    "optics:flux",
    "optics:lens",
    "wayland", "libxkbcommon", "systemd",   # runtime libs required by libiris
    "vulkan-loader",             # libvulkan ICD loader
]
```

Why each:
- **`cargo`/`rustc`** — building `src/main.rs` + `src/bin/*` into binaries.
- **`pkgconf`** — the `iris-sys`/`flux-sys`/`lens-sys` bindings bind against
  the system installs via pkg-config (they have no vendored C sources in
  `Cargo.lock`), exactly as the author's `optics/plan.toml` indicates with
  `-Dtests=false`.
- **`wayland`/`libxkbcommon`/`systemd`/`vulkan-loader`** — ABI-sensitive
  runtime libraries `libiris` dlsyms/links; tracked as link deps so the plan
  consumers re-forge when any of them change ABI.
- **`optics:iris`/`flux`/`lens`** — the library the plan links against;
  `optics:glyph` is a transitive runtime of `lens` but is not a direct link
  dep of the Rust binary, so it is **not** listed explicitly.

---

## 5. Pipeline (configure → compile → staging)

```toml
[pipeline.configure]
script = '''
cd source/unframed-${VERSION}
# No separate configure step: cargo reads Cargo.toml + Cargo.lock directly.
# This stage exists only to surface a clear error if the system pkg-config
# files are missing.
pkg-config --exists iris flux lens && \
  pkg-config --modversion iris flux lens
'''

[pipeline.compile]
script = '''
cd source/unframed-${VERSION}
export RUSTFLAGS="${RUSTFLAGS:-} -C strip=symbols"
cargo build --release --locked --bins
'''

[pipeline.staging]
script = '''
cd source/unframed-${VERSION}
install -Dm755 ../../target-*/release/ufm           ${STAGING_DIR}/usr/bin/ufm
install -Dm755 ../../target-*/release/unframed      ${STAGING_DIR}/usr/bin/unframed
install -Dm755 ../../target-*/release/ufm-msg       ${STAGING_DIR}/usr/bin/ufm-msg
install -Dm755 ../../target-*/release/unframed-msg  ${STAGING_DIR}/usr/bin/unframed-msg
install -Dm644 files/unframed.desktop ${STAGING_DIR}/usr/share/applications/unframed.desktop
install -Dm644 files/config           ${STAGING_DIR}/etc/ufm/config
'''
```

Notes:
- `cargo build --release --locked --bins` — `--locked` keeps the committed
  `Cargo.lock` (avoids dependency drift), `--bins` skips lib-only builds.
- ABI checks (`INTEGRITY_*`/`wright check`) will detect any failure to find
  pkg-config at build time; the configured early-exit gives a clearer message.
- The `unframed` and `ufm` binaries are byte-identical payload copies (alias
  binaries written in 3 lines each), so no dedup is needed.

---

## 6. Outputs

```toml
[[output]]
name = "unframed"
description = "Ultra-fast Wayland-native image viewer (ufm) — Optics (iris/flux/lens)"
include = [
  "/usr/bin/ufm",
  "/usr/bin/unframed",
  "/usr/bin/ufm-msg",
  "/usr/bin/unframed-msg",
  "/usr/share/applications/unframed.desktop",
  "/etc/ufm/config",
]
runtime_deps = [
  "optics:iris",
  "optics:flux",
  "optics:lens",
  "vulkan-loader",
  "wayland",
  "libxkbcommon",
  "systemd",
  "glibc",
]
```

Single output (mirrors the `optics` convention of concrete, consumable
outputs; `ufm` and `unframed-msg` are the same package's bins).

---

## 7. Verification Plan (how we prove it works)

### 7.1 Static gates (required by repo `AGENTS.md` and by wright)
- `wright lint unframed` — plan syntax/logical integrity.
- `cargo clippy --all-targets` (in the forge workspace, `--locked`).
- `cargo test --all-targets` — the repo's own test suite (34 tests covering
  Netpbm P1–P7, SVG, GIF animation, viewport transforms, navigator, trie
  binds, IPC roundtrip).
- `wright check optics:iris` / `wright check optics:flux` / `wright check
  optics:lens` after the deployment, so the registry tracks the Optics ABI.

### 7.2 Build-time verification
- `wright build unframed --until-stage=staging` → verify the staging tree
  contains the 4 binaries + desktop entry + config.
- `wright build unframed --seal` → archive the staged tree, then
  `wright merge` it (`wright-install --dry-run` first).

### 7.3 Live runtime verification (manual / integration, Wayland compositor)
The repo ships two harnesses. On this machine they currently **fail** because
`target/release` is absent (the release binaries have never been built
locally); the smoke script `tools/verify_live_run.sh` exits at the
`./target/release/ufm: No such file or directory` step:

- `./tools/generate_test_fixtures.sh /tmp/ufm-fixtures` — regenerates fixtures
  (SVG, P1–P7, animated GIF, transparent PNG).
- `./tools/verify_live_run.sh` — launches the built `ufm`, confirms the
  Wayland window via `tessera window`, captures screenshots from the
  compositor, verifies SVG vector + PPM pixels through `PIL`, drives the
  viewer over IPC (`ufm-msg $PID "rotate by 90"`, `"next"`, `"quit"`).
- `ufm /tmp/ufm-fixtures/vector_sample.svg sample_p3_ascii.ppm` interactively.

**Exit criteria**: `verify_live_run.sh` fully green (SVG pixel pass, PPM
pixel pass, IPC rotation+navigation, clean `quit` with socket unlink).

---

## 8. Rollout Steps (execution checklist)

1. Write `unframed/plan.toml` into `/var/lib/wright/plans/unframed/`.
2. `wright lint unframed` → fix any plan schema complaints.
3. `wright build unframed --until-stage=staging` — confirm the 4 binaries land
   in the staging tree (catch missing pkg-config / missing headers early).
4. `wright build unframed --seal` — produce `.wright.tar.zst` archive.
5. `wright install unframed` (or `wright merge <archive>`) — deploy.
6. `wright check` — registry integrity + `--deep` ELF DT_NEEDED probe: verify
   the `ufm` RPATH resolves `libiris.so.0.0.66` etc. without conflicts.
7. Run `tools/verify_live_run.sh` from a fresh clone of the repo → expect
   **full green** (previously failing only at the missing release binary).
8. Open the packaged `ufm.desktop` entry from a file manager (optional,
   environment permitting) — MIME types and icon resolve.
9. Commit `unframed/plan.toml` to the plans repo (same lone-commit style as
   the repo itself; no force pushes, per AGENTS.md).

---

## 9. Risks & Open Items

- **Wayland sandboxing**: wright forges in a sandbox; Wayland socket access
  during a *live* build stage is not (and should not be) granted. The live
  pixel/IPC check in §7.3 runs post-merge on the host, exactly like the
  author's own `verify_live_run.sh`. No change to the plan pipeline is
  required; it's the documented manual step.
- **`unframed` binary naming duplication**: 4 bins from one source crate —
  the `unframed`/`unframed-msg` aliases duplicate bytes of `ufm`/`ufm-msg`.
  This matches upstream intent (ADR-0003: canonical `ufm` naming) and is kept
  for compatibility with existing scripts/desktop entries.
- **Upstream immaturity**: `v0.0.1` is the first release and the whole repo is
  a single commit; expect rapid API churn in `iris`/`flux`/`lens`. The plan
  pins `version` explicitly, so bumps are one-line edits (`0.0.1 → 0.0.2`)
  plus `wright install unframed` to re-forge.

---

## 10. Summary

| Decision | Choice |
| :--- | :--- |
| Build system | cargo (`--release --locked --bins`) |
| Link model | system Optics via pkg-config `-sys` crates |
| Version pin | `v0.0.1` upstream tag; deps pinned by committed `Cargo.lock` + `optics v0.0.66` |
| Outputs | 1 package: 4 binaries + desktop entry + `/etc/ufm/config` |
| Deps | `cargo/rustc/pkgconf` + `optics:iris/flux/lens` + wayland/xkb/systemd/vulkan-loader |
| Verification | `wright lint` → `cargo clippy` → `cargo test` → `wright build --seal` → `wright merge` → `wright check` + host `verify_live_run.sh` |
| Matching precedent | `optics/plan.toml` (git tar.gz source, `SHA256=SKIP`, meson→staging) |