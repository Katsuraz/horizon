# Skyline Fabric 26.3 bridge import audit

Status: source audit in progress. No bridge runtime code has been imported yet.

## Reference source

- Repository: https://github.com/Antsahw/Skyline
- Import branch: `java-bridge` (the branch named by the upstream `docs/java-bridge.md`), not the repository's `multiversion` default branch.
- Bridge architecture: https://github.com/Antsahw/Skyline/blob/java-bridge/docs/java-bridge.md
- Licence on the `java-bridge` branch: MIT. Preserve the copyright and permission notice from its LICENSE when copying substantial source.
- Do not use the `multiversion` branch's current LICENSE as a substitute for checking the selected source branch. Its licence file differs.

## Compatibility findings

1. The reference `crates/horizon-jvm` is a real bridge crate, not a standalone loader. It depends on `horizon-port-pack`, `horizon-prepare`, JNI, dynamic JVM loading, Fabric library fetching, TLS, ZIP handling, and a headless GPU path.
2. The target repo already has `horizon-port-pack` and `horizon-prepare`, and its client already uses wgpu 30.0.1. Those are promising matches, but they do not prove source compatibility.
3. The target client currently has no `java-mods` feature and no `horizon-jvm` workspace member.
4. The bridge also requires game-side hooks and mirror/runtime integration. Importing only `horizon-jvm` would not provide working Java mod support.
5. The target workspace advertises Rust 1.85, while the target client package requires Rust 1.90 and the reference bridge package declares Rust 1.90. The actual CI/build toolchain must be checked before enabling it.
6. Do not import the reference's 1.20.1 or Forge/NeoForge bridge paths. The scope remains Fabric 26.3 only.

## Import sequence

- [ ] Pin and record the exact `java-bridge` source commit before copying code.
- [ ] Compare the reference and target workspace versions of shared crates used by the bridge.
- [ ] Import `horizon-jvm` source, build script, Java bridge sources, and only the Fabric 26.3 mixins/platform files.
- [ ] Add the workspace member and a disabled-by-default `java-mods` feature to the client.
- [ ] Port the game-side hook points in small compileable batches; keep the no-feature build unchanged.
- [ ] Build and test with the exact supported toolchain before claiming support.

## Safety and distribution

- Never commit Minecraft jars, assets, downloaded Java runtimes, user mod jars, or generated mod-content caches.
- Keep Fabric Loader, Fabric API, Mixin, ASM, and other third-party jars downloaded and hash-pinned as the reference does; do not vendor them.
- Preserve MIT attribution and any separate notices for third-party code. Check each copied file's provenance rather than assuming every file has the repository's licence.
- Keep existing `.hmod` and `.hnmod` behavior intact.


## Pinned upstream revision and source inventory

Pinned reference:
- Branch: `Antsahw/Skyline:java-bridge`
- Exact commit: `99e8ba80497e0515909af4601a4b078020034d2c`
- Commit URL: https://github.com/Antsahw/Skyline/commit/99e8ba80497e0515909af4601a4b078020034d2c
- Commit date: 2026-11-09 (upstream branch HEAD at audit time)

The recursive Git tree for that commit contains the following relevant 26.3 Fabric bridge groups:
- `crates/horizon-jvm/Cargo.toml`, `build.rs`, `fabric-api.tsv`, `fabric-libs.tsv`
- Rust runtime/JNI files under `crates/horizon-jvm/src/` (including `lib.rs`, `runtime.rs`, `libs.rs`, `events.rs`, `content.rs`, `platform.rs`, `world.rs`, `device.rs`, `facade.rs`, and GPU helpers)
- Fabric bootstrap Java under `crates/horizon-jvm/java/dev/horizonlab/bridge/`
- Fabric 26.3 platform Java and mixins under `crates/horizon-jvm/java/platform/`
- Game-side bridge hooks under `crates/horizon-client/src/game/java_mods*` and `java_server*`
- Bridge tests under `crates/horizon-jvm/tests/`

Explicitly exclude from the import:
- `crates/horizon-jvm/src/boot112.rs`, `neoforge.rs`
- `crates/horizon-jvm/java/neoforge/`, `platform112/`, `c112/`, and `neo/`
- `crates/horizon-jvm/tests/boot112.rs`
- unrelated upstream workspace crates and application features.

The source tree is larger than a single crate import. The next safe unit is the dependency/build-system comparison and a path-by-path import manifest, before creating copied source files.
