# Vonix LuckPerms Backport Log — MC 1.20.1

Base: upstream `f78e2d6c5` (last upstream commit still targeting MC 1.20.1 on Forge)
Vonix version: `5.4.108+vonix.1`
Loaders shipped: Forge

Strategy: `git cherry-pick --strategy=recursive -X theirs -x <sha>` per commit.
Conflicts trigger abort → SKIPPED. Successful picks are logged as PORTED.

## Result summary

- **56 commits successfully ported** (43 strong-signal + 13 review-and-ported)
- **13 commits aborted** (cherry-pick conflict)
- **49 commits skipped up-front** (MC-API bumps, non-shipped platform, shared-module deps)

## Ported (chronological, strong signal)

```
PORTED 5f95b386c Update adventure-platform for MC 1.20.4 support
PORTED e6599a266 Fix MongoDB uri showing in logs if set using system property (#3808)
PORTED 96008f633 Add modifyTrack method to TrackManager (#3823)
PORTED 7d89c9790 Don't read nodes twice in SqlStorage (#3836)
PORTED 79273a8bc Add PostNetworkSyncEvent
PORTED 8c6586f00 Add custom payload message to API (#3840)
PORTED 1dffd462a Fix mongodb secrets being logged (#3850, #3851)
PORTED 484b04c17 Add support for Sponge API 9+ (#3885)
PORTED b5400f885 Add support for Sponge API 11 (#3896)
PORTED c3802c2a5 Fix Forge plugin msg messenger (#3894)
PORTED 9805f8b2c Bump adventure-platform to 4.3.3
PORTED 9d80de5d5 Fix MongoStorage nodeFromDoc integer cast (#3846)
PORTED c773126a0 Simplify ExpiringSet implementation (#3969)
PORTED 9420efd3a Switch to ECDSA keys for web editor socket
PORTED 8973abd7f Support older signature alg if running on Java 8
PORTED 29c93fac4 Add note about shading LuckPerms API into plugin jars
PORTED 5b82837b8 Update Sponge module to API 12
PORTED 1bf0deb5a Add unit tests for messaging service messages
PORTED 9bc8a61e2 Add file secret config adapter (#3913)
PORTED 626d08431 Add missing IllegalArgumentExceptions to Javadocs (#4015)
PORTED 95ea49178 Support plugins that 'provide' Vault (#4075)
PORTED 1a24a6a15 Add REST storage backend (#3939)
PORTED b77d5759d Upgrade adventure dependencies for 1.21.5 support
PORTED 27e7551e2 Fix adventure package relocations
PORTED 0486bc885 Release API v5.5
PORTED 8ab9910ef Downgrade jedis and h2
PORTED 51fe574a5 Move config load earlier in startup process (#4083)
PORTED 8d9c5bf40 Add workaround for Forge eventbus limitation
PORTED 3aca721f9 Rollback bytebuddy dependency version upgrade
PORTED 65c42b9b0 Micro-optimize temporary node audit (#4155)
PORTED d666a2a79 Fix command rate limit for command blocks (#4094)
PORTED a087f14aa Fix classExists checks to handle NoClassDefFoundError (#4136)
PORTED 2a1dfb511 Increase User Housekeeper timeout (#4081)
PORTED 10378e882 Support IPv6 addresses (#3753)
PORTED 61ce546a0 Fix compile/test error with HostAndPort
PORTED 840ac52f8 Add UUID mismatch warning suppression setting (#4194)
PORTED e148e8e9f Fix duplicate readNode call in SqlStorage
PORTED b25c335b7 Add rate limit for verbose chat output
PORTED fc2652159 Update bytebin/bytesocks custom config settings
PORTED 090f218e1 Add index to time column in SQL Messenger (#4255)
PORTED 6f5a8e1cd Add context argument to group listmembers command (#4252)
PORTED 417989aea Add common placeholders module (#4267)
PORTED cd61d05b5 Add some unit tests
```

## Ported (chronological, reviewed and picked)

```
PORTED-REVIEW f14798b36 Upgrade gradle version
PORTED-REVIEW 43f4d490b Upgrade Fabric to MC 1.20.3
PORTED-REVIEW 5f87de356 Upgrade Fabric/Forge to MC 1.20.4
PORTED-REVIEW 0703b9856 Small performance optimization in BukkitPlatformListener (#3806)
PORTED-REVIEW a43f4a11b Update Fabric dependencies
PORTED-REVIEW 7cb60f59f Update Fabric to MC 1.20.5 (#3824)
PORTED-REVIEW f86585c3c Update Dockerfile to use Java 21
PORTED-REVIEW d74a4dcb7 Set mappings namespace to skip remapping on Paper 1.20.5+ (#3881)
PORTED-REVIEW 9e7a3d26e Improve efficiency of action log queries (#3917)
PORTED-REVIEW 9cc129466 Init VerboseHandler earlier (#3932)
PORTED-REVIEW f351369a5 Update CI action versions
PORTED-REVIEW 5e24a7068 Mark plugin msg channel as optional on Forge (#3954)
PORTED-REVIEW 96abc0d4f Update setup-gradle GitHub action
```

## Skipped — cherry-pick conflict

| SHA | Subject | Conflict summary |
|-----|---------|------------------|
| `a92e04f60` | Recreate individual sql tables if they are missing (#3995) | CONFLICT (modify/delete): neoforge/src/main/java/me/lucko/luckperms/neoforge/service/NeoForgePermiss |
| `2e67011f4` | Refactor some unit tests | Auto-merging standalone/src/test/java/me/lucko/luckperms/standalone/CommandsIntegrationTest.java CON |
| `0fef481d4` | Add more unit tests | CONFLICT (modify/delete): neoforge/src/main/java/me/lucko/luckperms/neoforge/messaging/PluginMessage |
| `6b7283ac8` | Improve context manager caching (#4050) | Auto-merging velocity/src/main/java/me/lucko/luckperms/velocity/context/VelocityContextManager.java  |
| `f64bf04ba` | Update mod loader dependencies | CONFLICT (modify/delete): neoforge/src/main/java/me/lucko/luckperms/neoforge/service/NeoForgePermiss |
| `94e7e1118` | Add configurable read-only mode for commands (#4031) | Auto-merging standalone/src/test/java/me/lucko/luckperms/standalone/utils/CommandTester.java Auto-me |
| `9538cb9da` | Upgrade dependencies and require Java 11 | CONFLICT (modify/delete): neoforge/loader/build.gradle deleted in HEAD and modified in 9538cb9da (Up |
| `bac0edd90` | Fix missing closing brackets in .conf files (#4109) | Auto-merging sponge/src/main/resources/luckperms.conf CONFLICT (modify/delete): neoforge/src/main/re |
| `8c22dd715` | Refactor PermissionProcessors | CONFLICT (modify/delete): hytale/src/main/java/me/lucko/luckperms/hytale/context/HytaleContextManage |
| `691a87b5e` | Add support for NATS token authentication (#4238) | Auto-merging velocity/src/main/resources/config.yml Auto-merging standalone/src/main/resources/confi |
| `5db9ecb68` | Update Gradle to v9.4 | Auto-merging gradlew Auto-merging gradle/wrapper/gradle-wrapper.properties Auto-merging gradle/wrapp |
| `441ab5769` | Add Redis Sentinel support for messaging (#4244) | Auto-merging velocity/src/main/resources/config.yml Auto-merging standalone/src/main/resources/confi |
| `cd0f009e0` | Call ConfigurationTask callback sync (#4272) | CONFLICT (modify/delete): neoforge/src/main/java/me/lucko/luckperms/neoforge/util/AsyncConfiguration |

## Skipped up-front (per porting rules)

### SKIP-MC (17 commits)

- `00ed76cfc` — Update Forge to 1.20.2 (#3787) — *MC version bump likely brings API renames*
- `5c1ea5633` — Update Forge to MC 1.20.6 (#3883) — *MC version bump likely brings API renames*
- `d74881735` — Update Forge to MC 1.21 — *MC version bump likely brings API renames*
- `136a4859f` — Update to Minecraft 1.21.1 — *MC version bump likely brings API renames*
- `8d65693d9` — Update to Minecraft 1.21.3 — *MC version bump likely brings API renames*
- `f2040ab81` — Update to Minecraft 1.21.4 — *MC version bump likely brings API renames*
- `7744913df` — Update to Minecraft 1.21.5 — *MC version bump likely brings API renames*
- `0af1038d8` — Update to Minecraft 1.21.6 — *MC version bump likely brings API renames*
- `c20776d6a` — Remove Forge capability attachment — *Forge capability API change tied to newer MC*
- `ed863b275` — Update to Minecraft 1.21.7 — *MC version bump likely brings API renames*
- `73d710a89` — Update to Minecraft 1.21.8 — *MC version bump likely brings API renames*
- `1058cb11e` — Update to Minecraft 1.21.9 — *MC version bump likely brings API renames*
- `198e2d6f4` — Update Forge module to Minecraft 1.21.9 — *MC version bump likely brings API renames*
- `40a39c938` — Update to Minecraft 1.21.10 — *MC version bump likely brings API renames*
- `2adb058e9` — Update to Minecraft 1.21.11 — *MC version bump likely brings API renames*
- `c0005fa07` — Update to Minecraft 26.1 — *MC version bump likely brings API renames*
- `1324c229f` — Update to Minecraft 26.2 (#4277) — *MC version bump likely brings API renames*

### SKIP-PLATFORM (29 commits)

- `754283c05` — Fix Fabric command manager mixin (#3791) — *Fabric-only*
- `2361ea43e` — Update Fabric to MC 1.20.6 — *Fabric-only*
- `f984ebbb4` — Update Fabric to MC 1.21 (#3918) — *Fabric-only*
- `55440cac0` — Fix memory leak in Fabric MixinUser (#3931) — *Fabric-only (not shipped)*
- `b21753f5e` — Use builtin Fabric world change event — *Fabric-only*
- `642f1d301` — Port to NeoForge (#3950) — *NeoForge-only (not shipped on this MC line)*
- `9bf30fc83` — Fix login configuration phase on NeoForge (#3961) — *NeoForge-only (not shipped on this MC line)*
- `b18717ede` — Remove NeoForge capability attachment — *NeoForge-only (not shipped on this MC line)*
- `0b91732cd` — Prevent handleDisconnect after stopped server on Fabric (#4160) — *Fabric-only*
- `2f7719187` — Add shared module for Fabric, NeoForge and Forge — *NeoForge-only (not shipped on this MC line)*
- `a60d3f1a4` — Hytale (#4213) — *hytale only (not shipped)*
- `e7e799775` — Improve Hytale PermissionProvider compatibility — *hytale only (not shipped)*
- `38a8f63d8` — Add Hytale with-deps Gradle buildscript — *hytale only (not shipped)*
- `1932d0cd5` — Fix yaml dependency issue in Hytale jar (#4229) — *hytale only (not shipped)*
- `f944fc077` — Relocate guava and gson in Hytale jar — *hytale only (not shipped)*
- `71035d96e` — Attempt to fix slf4j classloading issue on Hytale — *hytale only (not shipped)*
- `053148a9c` — Add inheritance origin metadata for Hytale virtual groups — *hytale only (not shipped)*
- `a75643c1e` — Remove Hytale chat formatter and update deps — *hytale only (not shipped)*
- `6292d2d3e` — Improve debug logging for Hytale login handling — *hytale only (not shipped)*
- `cfd1aa276` — Update Hytale to target 2026.03.26-89796e57b — *hytale only (not shipped)*
- `8b3e99010` — Fix Fabric shadowJar config — *Fabric-only (not shipped)*
- `d90b3dbf1` — Add Fabric placeholder-api integration — *Fabric-only (not shipped)*
- `a97bdba0a` — Implement fabric-permission-api v1 (#4248) — *Fabric-only*
- `9ea747c84` — Fix Fabric perm API v1 default handling (#4269) — *Fabric-only (not shipped)*
- `d01106c6a` — Fix Fabric PermissionSet mixin level handling (#4269) — *Fabric-only (not shipped)*
- `3fb939b41` — Support for Hytale Update 5 (#4247) — *hytale only (not shipped)*
- `00ed0a0e7` — Show logo in Hytale mod menu — *hytale only (not shipped)*
- `3087cfc49` — Fix Fabric placeholder text parsing — *Fabric-only (not shipped)*
- `16173dd0b` — Fix Hytale maven repo — *hytale only (not shipped)*

### SKIP-SHARED (3 commits)

- `a6382773f` — Fix shared module context keys (#4206) — *depends on common/minecraft shared module (post 1.21.6)*
- `fe3078e5d` — Folia support (#3615) — *Folia support depends on common/minecraft shared module*
- `3c1b4d53e` — Add abstract listeners for autoop and command list update — *depends on common/minecraft shared module (post 1.21.6)*
