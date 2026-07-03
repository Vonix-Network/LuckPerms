# Changelog

All notable changes to this Vonix LuckPerms fork are documented here.

Version scheme: `<upstream-luckperms-version>+vonix.N` — the base is the exact
upstream LuckPerms line this branch tracks; `+vonix.N` is a semver local build
identifier for our maintenance releases.

## [5.4.56+vonix.1] - 2026-07-03

### Vonix baseline
- Forked from upstream LuckPerms at `ed9dd031c` — the last upstream commit
  that still targeted Minecraft 1.19.2 on both Forge and Fabric.
- Riding upstream `v5.4 + 56 commits` on the 1.19.2 line.
- **Loaders shipped:** Forge, Fabric (both aligned on 1.19.2 at this anchor).

### Rebrand
- `build.gradle` `project.ext.fullVersion` → `5.4.56+vonix.1`.
- `forge/loader/.../mods.toml` `displayURL` → Vonix repo, `credits` →
  Vonix Network fork attribution preserving upstream authorship.
- CHANGELOG + BACKPORT-LOG scaffolded.

### Ported from upstream after the base anchor
See `BACKPORT-LOG.md`.

### Known caveats
- Minecraft 1.19.2 is no longer supported by upstream LuckPerms. Later
  upstream commits that only exist on newer MC branches will not be
  automatically portable; each is triaged in `BACKPORT-LOG.md`.
