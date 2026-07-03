# Changelog

All notable changes to this Vonix LuckPerms fork are documented here.

Version scheme: `<upstream-luckperms-version>+vonix.N` — the base is the exact
upstream LuckPerms line this branch tracks; `+vonix.N` is a semver local build
identifier for our maintenance releases.

## [5.4.108+vonix.1] - 2026-07-03

### Vonix baseline
- Forked from upstream LuckPerms at `f78e2d6c5` — the last upstream commit
  that still targeted Minecraft 1.20.1 on the Forge platform.
- Riding upstream `v5.4 + 108 commits` on the 1.20.1 line.
- **Loaders shipped:** Forge only.
- **Fabric:** not shipped in this Vonix release. By the last commit on the
  Forge 1.20.1 line, upstream Fabric had already moved to 1.20.2.

### Rebrand
- `build.gradle` `project.ext.fullVersion` → `5.4.108+vonix.1`.
- `forge/loader/.../mods.toml` `displayURL` → Vonix repo, `credits` →
  Vonix Network fork attribution preserving upstream authorship.
- CHANGELOG + BACKPORT-LOG scaffolded.

### Ported from upstream after the base anchor
See `BACKPORT-LOG.md`.

### Known caveats
- Minecraft 1.20.1 is no longer supported by upstream LuckPerms. Later
  upstream commits that only exist on newer MC branches will not be
  automatically portable; each is triaged in `BACKPORT-LOG.md`.
