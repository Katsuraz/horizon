# Fabric 26.3 Java bridge integration

Status: **Phase 0 complete; bridge import audit completed; source integration not yet started.**

Target: Fabric mods compiled for Minecraft Java 26.3 only. The 1.20.1 and Forge bridges are explicitly out of scope.

## Baseline

- Horizon currently supports `.hmod` content packs and `.hnmod` native Rust mods.
- The current client has no `java-mods` Cargo feature and no embedded JVM bridge.
- Skyline's 26.3 implementation is the reference implementation. It uses an in-process JVM, JNI, Fabric Loader, the real 26.3 runtime and unchanged Fabric mod jars.
- The Skyline 26.3 bridge is not just a loader. It includes Java platform code, Rust JNI/runtime code, game hooks, content conversion, server/world mirroring, client screens, entities, world generation, and tests.

## Scope

Included:
- Fabric 26.3 JARs in `mods-java/`.
- Fabric Loader and required libraries/dependencies.
- In-process JVM (JNI).
- Mod content conversion/cache and runtime hooks.
- Tests with real mod jars and headless/gameplay verification.

Excluded:
- Fabric 1.20.1.
- Forge and NeoForge.
- Any per-mod `.hmod` conversion as the primary Java-mod workflow.
- Changing or repackaging original mod JARs.

## Integration phases

### Phase 0 — Repository baseline (complete)
- [x] Inspect Katsuraz/horizon README, client Cargo features, and existing mod documentation.
- [x] Confirm the current client does not include Skyline's Java bridge.
- [x] Create an isolated integration branch.
- [x] Read Skyline's 26.3 bridge architecture and build instructions.

### Phase 1 — Import and build the 26.3 bridge (next)
- [ ] Pin the exact Skyline `java-bridge` source commit and record upstream attribution/licences. See [the import audit](skyline-26.3-import-audit.md).
- [ ] Import only 26.3 bridge crates, Java sources, platform mixins, and required tooling.
- [ ] Exclude all 1.20.1/Forge/NeoForge bridge code and workflows.
- [ ] Wire the `java-mods` feature through the client workspace.
- [ ] Build with the feature disabled and enabled.

### Phase 2 — Runtime and mod directory
- [ ] Add `mods-java/` discovery in the game directory.
- [ ] Resolve Java 25 runtime/JDK requirements and Fabric 26.3 libraries.
- [ ] Start/stop the JVM safely and report startup errors clearly.
- [ ] Keep vanilla Horizon startup unchanged when Java mods are disabled.

### Phase 3 — Content and gameplay integration
- [ ] Integrate mod content conversion and cache invalidation.
- [ ] Connect server tick, blocks, items, block entities, players, menus, and client screens.
- [ ] Add worldgen/entities/networking hooks only as required by the imported 26.3 bridge.
- [ ] Preserve existing `.hmod` and `.hnmod` behavior.

### Phase 4 — Verification
- [ ] Run bridge boot tests and regression tests.
- [ ] Test dependency resolution with Fabric API and representative dependency chains.
- [ ] Test a small gameplay set (content, mixin, machine, screen, worldgen, entity).
- [ ] Verify vanilla-only mode and modded mode separately.
- [ ] Document known unsupported mods and memory/performance requirements.

## Guardrails

- Do not claim Java mod support until the bridge builds and boots a real Fabric 26.3 runtime.
- Do not copy Skyline code without preserving its required attribution and licence notices.
- Do not commit Mojang game files, runtime downloads, mod JARs, or generated game assets.
- Keep each phase in a separate commit and update this file with tested results.
- Do not start the 1.20.1 or Forge work as part of this project.
