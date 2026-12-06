# Forge 1.20.1 Port

This branch is the dedicated backport target. The `main` branch remains the NeoForge 1.21.1 baseline.

## Target toolchain

- Minecraft: 1.20.1
- Forge: 47.4.x
- Java: 17
- ForgeGradle: 6.x
- Mixin: 0.8.5 with ForgeGradle remapping/refmap support

## Baseline inventory

The current source is a NeoForge 1.21.1 port of Axiom 5.4.2:

- about 770 Java source files;
- about 90 mixins;
- 226 runtime resources;
- embedded dependency jars built/remapped for the current 1.21.1 source;
- NeoForge payload networking and lifecycle integration;
- client rendering code that uses 1.21-era APIs.

This is a real backport, not a loader-name or Gradle-version substitution. Some Minecraft 1.21 APIs do not exist in 1.20.1, and some dependencies must be replaced or rebuilt for the target version.

## Porting phases

1. **Build foundation** — replace ModDevGradle with ForgeGradle 6, set Java 17 and Forge 47.4.x, configure official mappings, access transformers, Mixin refmaps and reobfuscation.
2. **Loader layer** — replace NeoForge entrypoint, mod/event buses, lifecycle events, client registration and platform helpers with Forge 1.20.1 equivalents.
3. **Networking** — replace 1.21 custom payload registration/distribution with Forge 1.20.1 networking while preserving Axiom packet serialization and protocol semantics.
4. **Minecraft API backport** — resolve 1.21-only classes/methods and adapt rendering, entity, world, block and resource APIs to 1.20.1.
5. **Mixin backport** — port target names/descriptors and injection points to 1.20.1, configure Forge refmaps, and verify every required mixin.
6. **Dependencies/resources** — provide 1.20.1-compatible Lattice, Axiom API and bundled libraries; retain compatible assets and data.
7. **Verification** — compile, package, launch client and dedicated server, then test multiplayer/networking and core editor workflows.

## Known high-risk areas

- The existing packet interfaces extend 1.21 `CustomPacketPayload`; Forge 1.20.1 needs a different transport.
- The current client mixin set contains targets and renderer state classes introduced or changed after 1.20.1.
- The existing Lattice/API jars are Mojmap-remapped for the current 1.21.1 workspace and cannot be assumed binary-compatible with 1.20.1.
- Access transformer members and method descriptors must be revalidated against 1.20.1 mappings.

## Progress tracking

Do not mark a phase complete based only on source edits. A phase is complete only after the relevant Forge 1.20.1 compile/runtime check succeeds. The existing NeoForge build logs and generated `build/` / `run/` contents are historical artifacts, not evidence that this Forge target builds.
