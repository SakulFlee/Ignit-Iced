# Why this fork exists

**orbital-iced** is a fork of [iced-rs/iced](https://github.com/iced-rs/iced),
consumed as the `Crates/orbital-iced` submodule of
[Orbital](https://forgejo.sakul-flee.de/SakulFlee/Orbital).

- **Fork point:** `8caf9e44` ("Inline `Instant::now` call in `winit` control
  flow", 2026-09-13) — upstream `master` at the time.
- **Delta:** 9 commits (7 changes + 2 merges) — `git log upstream/master..master`
  after `git remote add upstream https://github.com/iced-rs/iced.git && git fetch upstream master`.
- **Upstream head:** 110 commits ahead of us as of 2026-09-24
  (`git rev-list --count master..upstream/master`).

We fork because upstream iced does not build inside Orbital's workspace, does
not match Orbital's wgpu version, and does not compile for mobile targets.

This file exists so we don't forget *why* the fork happened and what to check
before going back.

## The complete delta

### `32ed3d49` — upgrade to wgpu v30

Orbital's workspace is on **wgpu 30** (text rendering matched to it via
`cryoglyph` from `sertonix/cryoglyph`, branch `wgpu-30`); upstream iced pins
**wgpu 29** (`wgpu = { version = "29", … }` upstream). Renderer internals,
quads, images, triangles, examples, and benches were moved to the wgpu 30 API.

### `119c76a37` — merge into the Orbital root workspace

The 133-line `[workspace]` section was removed: this checkout inherits
workspace metadata and dependency versions from Orbital's root `Cargo.toml`
(it is a path member of the engine workspace). Consequence: **this repo cannot
be built standalone** — a standalone checkout must scaffold a workspace root
above itself (see CI below).

### `05f6906d6` (+ merge `7a80cc4a`) — gate `arboard` and `modifier_supplement` on Android

Upstream pulls `arboard` for every non-wasm target and uses winit's
`modifier_supplement` extension under `#[cfg(not(target_arch = "wasm32"))]`;
neither exists on Android. Gated out in `winit/Cargo.toml`,
`winit/src/clipboard.rs`, and `winit/src/conversion.rs`. *(Still needed:
upstream `master` had the same ungated code on 2026-09-24.)*

### `b348cb79b` — gate `modifier_supplement` on iOS

Part of PR #1 (`fix/ios-input`): same story on iOS. `iced_winit`'s
`conversion.rs` moves the `modifier_supplement` path behind desktop-only cfgs,
so iOS joins the wasm32/Android fallback.

### `dbfb2d92e` — clippy fix

Remove a redundant `::default()` in `wgpu/src/layer.rs` so
`cargo clippy -- -D warnings` passes.

### `cee70d4b1` (+ merge `bfc560fd3`) — Forgejo CI

`.forgejo/workflows/check.yml` shadows upstream's `.github/workflows`. Because
of the workspace merge, the job scaffolds a workspace root at checkout: it
fetches Orbital `main`'s `Cargo.toml`, trims `members` to
`["Crates/orbital-iced", "Crates/ci-shim"]`, and generates the CI-only
`ci-android-shim` package (target-gated `winit/android-native-activity`
dependency so `iced_winit` resolves for `aarch64-linux-android` — feature
unification needs a non-target-gated consumer). Then it runs host, Android,
and iOS `cargo check`.

### `fix/iced-futures-doctest` — enable tokio for `iced_futures` doctests

Orbital merges the fork into the root workspace without the upstream examples,
so feature unification selects only `iced_futures/thread-pool`. The
`Subscription` doctest in `futures/src/subscription.rs` imports
`backend::default::time::every`, which only exists in the `tokio`, `smol`, and
wasm backends. A self dev-dependency on `iced_futures` with the `tokio` feature
makes the doctest compile during tests without changing production builds.

## Branches

- `master` — default; the living fork. Orbital pins it by submodule SHA
  (currently `bfc560fd3`).
- `0.1`–`0.14`, `latest`, `feature/*`, … — mirrors of upstream iced branches,
  kept for reference; do not develop against them.
- `fix/*` — feature branches, merged into `master` when done
  (e.g. `fix/ios-input`, PR #1).

## How to un-fork / stay in sync

The fork is deliberately thin and linear on top of upstream, so there are two
strategies:

1. **Stay synced (recommended): regularly `git merge upstream/master` into
   `master`.** The delta above is small enough to keep rebased/merged forever,
   and being 110 upstream commits behind is still cheap to catch up
   (`git merge upstream/master` as of 2026-09-24).
2. **Un-fork entirely** once upstream provides everything:
   - [ ] upstream wgpu ≥ 30 (on 2026-09-24: 29) — or Orbital downgrades
   - [ ] upstream gates `arboard` **and** `modifier_supplement` off Android
         and iOS — this *must* land upstream (the cfg lives inside
         `iced_winit`, so downstream can't fix it); tracked as the mobile
         entries above
   - [ ] clippy fix upstreamed (trivial)
   - [ ] workspace integration is inherently Orbital-local: un-forking means
         consuming upstream iced as an external dependency again (drop the
         submodule/path members from Orbital's workspace, delete `.forgejo`
         here)

Realistically the workspace integration and the CI scaffold never leave
Orbital, so the practical exit is strategy 1 (fork = upstream + tiny permanent
local delta), re-forking fresh from upstream whenever the mobile/wgpu items
tick.

*Last reviewed: 2026-09-24.*
