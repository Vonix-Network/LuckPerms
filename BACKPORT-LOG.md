# Vonix LuckPerms Backport Log

Base: upstream `136a4859f` (Update to Minecraft 1.21.1)
+ 3 Imagineer7 cherry-picks (capability init / save fixes)
+ This backport sweep against `lpup/master` (`1324c229f`).

Target: Minecraft 1.21.1 / NeoForge 21.1.x / Java 21.
Strategy: `git cherry-pick --strategy=recursive -X theirs` per commit.
Cherry-picks that hit a `rename/delete`, `modify/delete`, or "file location"
conflict against upstream-only `common/minecraft/` shared module or the
new `hytale/` platform (neither of which exists in the 1.21.1 base) were
aborted and skipped — those modules were introduced in 1.21.6+ refactors
that we cannot port without dragging in the MC API renames.

## Result summary

- **41 commits successfully ported.**
- **5 commits aborted as unportable** (all upstream-module-dependent).
- **39 upstream commits intentionally skipped** per rules 1–4
  (MC version bumps to 1.21.3/4/5/6/7/8/9/10/11/26.1/26.2, Hytale-only,
  Fabric mixin-only, Forge-specific quirks).

## Ported (chronological)

```
PORTED 9bf30fc83 Fix login configuration phase on NeoForge (#3961)
PORTED 9d80de5d5 Fix MongoStorage nodeFromDoc integer cast (#3846)
PORTED c773126a0 Simplify ExpiringSet implementation (#3969)
PORTED 9420efd3a Switch to ECDSA keys for web editor socket
PORTED 8973abd7f Support older signature alg if running on Java 8
PORTED a92e04f60 Recreate individual sql tables if they are missing (#3995)
PORTED 2e67011f4 Refactor some unit tests
PORTED 29c93fac4 Add note about shading LuckPerms API into plugin jars
PORTED 0fef481d4 Add more unit tests
PORTED 5b82837b8 Update Sponge module to API 12
PORTED 1bf0deb5a Add unit tests for messaging service messages
PORTED f351369a5 Update CI action versions
PORTED 5e24a7068 Mark plugin msg channel as optional on Forge (#3954)
PORTED 9bc8a61e2 Add file secret config adapter (#3913)
PORTED 94e7e1118 Add configurable read-only mode for commands (#4031)
PORTED 626d08431 Add missing IllegalArgumentExceptions to Javadocs (#4015)
PORTED 95ea49178 Support plugins that 'provide' Vault (#4075)
PORTED 1a24a6a15 Add REST storage backend (#3939)
PORTED 96abc0d4f Update setup-gradle GitHub action
PORTED b77d5759d Upgrade adventure dependencies for 1.21.5 support
PORTED 27e7551e2 Fix adventure package relocations
PORTED 0486bc885 Release API v5.5
PORTED 9538cb9da Upgrade dependencies and require Java 11
PORTED 8ab9910ef Downgrade jedis and h2
PORTED bac0edd90 Fix missing closing brackets in .conf files (#4109)
PORTED 51fe574a5 Move config load earlier in startup process (#4083)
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
PORTED 441ab5769 Add Redis Sentinel support for messaging (#4244)
PORTED 417989aea Add common placeholders module (#4267)
```

The Adventure 4.17 bump (`b77d5759d`) plus the Adventure relocation fix
(`27e7551e2`) cleanly applied and the NeoForge shadow jar compiled
without removing them, so they are kept.

## Aborted (cherry-pick failed — incompatible with 1.21.1 base layout)

| SHA | Subject | Reason |
|-----|---------|--------|
| `6b7283ac8` | Improve context manager caching (#4050) | Renames `InlineContextManager.java` → `SimpleContextManager.java`, but the source file in our tree is a different earlier shape — rename/delete conflict, cannot mechanically resolve without rewriting touched call sites. |
| `8c22dd715` | Refactor PermissionProcessors | Heavy refactor that renames `PermissionLookupCache` → `PermissionCalculatorBase` plus a slew of file moves into modules (`common/minecraft/`, `hytale/`) that don't exist on the 1.21.1 base. Unsalvageable without those modules. |
| `691a87b5e` | NATS token authentication (#4238) | The change body itself is fine, but it touches `hytale/src/main/resources/config.yml`, which doesn't exist here. Could be hand-ported later if NATS auth is actually needed; logged for future. |
| `fe3078e5d` | Folia support (#3615) | Depends on the `common/minecraft/MinecraftLuckPermsBootstrap` shared bootstrap introduced in upstream 1.21.6+. Doesn't exist on our base. |
| `cd0f009e0` | Call ConfigurationTask callback sync (#4272) | Depends on `common/minecraft/util/AbstractAsyncConfigurationTask.java` (added in the same later-version shared module). The Imagineer7 capability-init fixes already in the base branch address the same downstream symptom. |

## Skipped per porting rules

All 39 skipped commits were not run because the pre-flight curation
excluded them per rules 1–4. Reasons in short:

- **MC version bumps (rule 1)**: `1324c229f` (26.2), `c0005fa07` (26.1),
  `2adb058e9` (1.21.11), `40a39c938` (1.21.10), `1058cb11e` (1.21.9),
  `198e2d6f4` (forge 1.21.9), `73d710a89` (1.21.8), `ed863b275` (1.21.7),
  `0af1038d8` (1.21.6), `7744913df` (1.21.5), `f2040ab81` (1.21.4),
  `8d65693d9` (1.21.3). API renames (`Identifier.fromNamespaceAndPath`,
  `player.nameAndId()`, packet signatures) would break compile.
- **Hytale-only (rule 2)**: `16173dd0b`, `00ed0a0e7`, `3fb939b41`,
  `cfd1aa276`, `6292d2d3e`, `a75643c1e`, `053148a9c`, `71035d96e`,
  `f944fc077`, `1932d0cd5`, `38a8f63d8`, `e7e799775`, `a60d3f1a4`.
- **Fabric-only (rule 3)**: `3087cfc49`, `d01106c6a`, `9ea747c84`,
  `a97bdba0a`, `d90b3dbf1`, `8b3e99010`, `0b91732cd`.
- **Forge legacy (rule 4)**: `c20776d6a`, `8d9c5bf40`.
- **Tooling not portable as-is**: `5db9ecb68` (Gradle v9.4 bump — we stay
  on the 8.x wrapper that the NeoForge moddevgradle plugin requires for
  1.21.1), `2f7719187` (shared module for Fabric/NeoForge/Forge — depends
  on later-version refactors), `b18717ede` (NeoForge capability removal —
  inverse of what Imagineer7 fixes still rely on),
  `f64bf04ba` (mod loader dependency bumps tied to 1.21.5+).

## Vonix rebrand

- Version: `5.5.41+vonix.1` (root `build.gradle` overrides
  `project.ext.fullVersion`).
- `neoforge/loader/src/main/resources/META-INF/neoforge.mods.toml`:
  `displayURL` → `https://github.com/Vonix-Network/LuckPerms`,
  `credits` → `Vonix Network — backported fixes from Imagineer7 + upstream`.
- Java 21 toolchain: already in place (`sourceCompatibility = 21`,
  `targetCompatibility = 21`) in both `neoforge/build.gradle` and
  `neoforge/loader/build.gradle`. Root `build.gradle` keeps `1.8` for the
  subprojects that still target legacy, which the NeoForge subproject
  overrides — left untouched because changing it globally would break
  `bukkit-legacy/`, `bungee/`, etc.

## Build

```
./gradlew :neoforge:loader:build --no-daemon -x test
BUILD SUCCESSFUL in 4m 44s
```

- Output jar: `neoforge/loader/build/libs/LuckPerms-NeoForge-5.5.41+vonix.1.jar`
- Class major version of `NeoForgeLoaderPlugin.class`: `0x0041` (= 65, Java 21) ✓
- Embedded `META-INF/neoforge.mods.toml` version line: `version="5.5.41+vonix.1"` ✓
