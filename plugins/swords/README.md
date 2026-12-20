# Fleet Swords

[Fleet Series](../../README.md) · [Game modes](../../MODES.md) · [Setup](../../SETUP.md)

Give mob grinders a weapon upgrade path.

**Progression** · Listing 1.0 · Local descriptor 1.0.0 · [Version notes](../../VERSIONS.md)

## First test

Give a sword to a test player. Defeat one configured mob, inspect stats and confirm that a second kill changes the expected counter.

Check mobs.yml for the mob definition. The default config does not enforce mob requirements.

## Commands

Aliases: swords, fleetswords, fleetsword

- `/sword help`
- `/sword stats [player]`
- `/sword level [player]`
- `/sword give <player>`
- `/sword admin`
- `/sword reload`
- `/sword enchants`

## Permissions

| Node | Default | Purpose |
| --- | --- | --- |
| `fleetswords.use` | `true` | Use Fleet Swords and the enchantment menu. |
| `fleetswords.admin` | `op` | Manage Sword progression, give items, and reload configuration. |

## Default files

Compare these bundled examples with `plugins/FleetSwords/` from your installed build. [Message reference](MESSAGES.md)

- [config.yml](defaults/config.yml)
- [mobs.yml](defaults/mobs.yml)

## Plugin metadata

Reference only. The server reads these declarations inside the JAR. Optional load order entries do not guarantee compatibility.

```yaml
softdepend: [HarvesterHoe, FleetPickaxes, Vault, PlaceholderAPI]
commands:
  sword:
    description: Fleet Swords commands
    usage: /sword help
    aliases: [swords, fleetswords, fleetsword]
    permission: fleetswords.use
permissions:
  fleetswords.use:
    description: Use Fleet Swords and the enchantment menu.
    default: true
  fleetswords.admin:
    description: Manage Sword progression, give items, and reload configuration.
    default: op
    children:
      fleetswords.use: true
```
