# Vonix LuckPerms Backport Log — MC 1.18.2

Base: upstream `48e5f428b` (last upstream commit still targeting MC 1.18.2 on Forge)
Vonix version: `5.4.35+vonix.1`
Loaders shipped: Forge

## Strategy

Applied a **narrow filter**: only cherry-picked upstream commits whose files touch
safe modules (`common/util`, `common/storage` implementations, `common/messaging`,
`common/context`, `common/config`, `common/verbose`, `common/commands`, resources,
tests). Any commit touching `api/`, `common/event`, `common/model`, `common/node`,
`common/plugin/bootstrap`, `common/http`, `common/webeditor`, `common/backup`,
`common/loader`, `common/dependencies`, `common/placeholders`, or any
platform-loader dir was skipped up-front to avoid API-surface drift between
v5.4 and v5.5.

## Result summary

- **15 commits ported** (from 17 narrow-filter candidates)
- **2 commits aborted** (cherry-pick conflict)
- **174 commits skipped up-front** (touched risky files)
- **191 total upstream commits since the fork anchor**

## Ported

```
PORTED ed9dd031c Add basic rate-limit for commands (#3546)
PORTED 3ecdeacaf Add more unit tests (#3555)
PORTED 1f8b66cfe Fix suffix.duplicates config setting being ignored (#3592, #3590)
PORTED 4037570fb Add 'paste' to verbose command tab completions (#3598)
PORTED e61ac8bef Add tests for messages/components/translations
PORTED cfe0d806a Add date on hover to actionlog (#3597)
PORTED 964027126 Reattempt RabbitMQ connection on first attempt
PORTED 71416baff Use driver class instead of datasource for Postgres (#3705)
PORTED e6599a266 Fix MongoDB uri showing in logs if set using system property (#3808)
PORTED 7d89c9790 Don't read nodes twice in SqlStorage (#3836)
PORTED 1dffd462a Fix mongodb secrets being logged (#3850, #3851)
PORTED 9d80de5d5 Fix MongoStorage nodeFromDoc integer cast (#3846)
PORTED 1bf0deb5a Add unit tests for messaging service messages
PORTED e148e8e9f Fix duplicate readNode call in SqlStorage
PORTED b25c335b7 Add rate limit for verbose chat output
```

## Skipped — conflict

| SHA | Subject | Conflict summary |
|-----|---------|------------------|
| `10378e882` | Support IPv6 addresses (#3753) | CONFLICT (modify/delete): common/src/main/java/me/lucko/luckperms/common/messagi |
| `61ce546a0` | Fix compile/test error with HostAndPort | CONFLICT (modify/delete): common/src/main/java/me/lucko/luckperms/common/messagi |

## Post-port compile fixes

- Fixed `common/util/DurationFormatter`: adventure `PlainComponentSerializer.plain()` → `PlainTextComponentSerializer.plainText()` (adventure 4.11+ API rename).
- Renamed `common/storage/implementation/sql/connection/hikari/PostgreConnectionFactory.java` → `PostgresConnectionFactory.java`.
- Fixed `common/storage/StorageFactory` references.

## Settings.gradle

Reduced to `api`, `common`, `common:loader-utils`, `forge`, `forge:loader`, `forge:forge-api`.
Dropped: `fabric` (upstream had moved Fabric off this MC line by the anchor),
`common:minecraft` (never existed on this fork line),
`bukkit` / `bukkit-legacy` / `bungee` / `sponge` / `velocity` / `nukkit` / `standalone` (out of scope for this Forge maintenance jar).
