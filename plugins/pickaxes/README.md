# Fleet Pickaxes

[Fleet Series](../../README.md) · [Game modes](../../MODES.md) · [Setup](../../SETUP.md)

Reward mining with enchantments and tool progression.

**Progression** · Listing 1.0 · Local descriptor 1.0.0 · [Version notes](../../VERSIONS.md)

## First test

Give a test player a pickaxe. Mine a naturally generated block and a player-placed copy. Compare the two results in stats.

Placed blocks are ignored by default. Check currency.mode before connecting an existing farming economy.

## Commands

Aliases: pickaxes, fleetpickaxes, fleetpickaxe

- `/pickaxe help`
- `/pickaxe stats [player]`
- `/pickaxe level [player]`
- `/pickaxe give <player>`
- `/pickaxe admin`
- `/pickaxe reload`
- `/pickaxe enchants`

## Permissions

| Node | Default | Purpose |
| --- | --- | --- |
| `fleetpickaxes.use` | `true` | Use Fleet Pickaxes and the enchantment menu. |
| `fleetpickaxes.admin` | `op` | Manage Pickaxe progression, give items, and reload configuration. |

## Default files

Compare these bundled examples with `plugins/FleetPickaxes/` from your installed build. [Message reference](MESSAGES.md)

- [config.yml](defaults/config.yml)

## Plugin metadata

Reference only. The server reads these declarations inside the JAR. Optional load order entries do not guarantee compatibility.

```yaml
softdepend: [HarvesterHoe, Vault, PlaceholderAPI]
commands:
  pickaxe:
    description: Fleet Pickaxes commands
    usage: /pickaxe help
    aliases: [pickaxes, fleetpickaxes, fleetpickaxe]
    permission: fleetpickaxes.use
permissions:
  fleetpickaxes.use:
    description: Use Fleet Pickaxes and the enchantment menu.
    default: true
  fleetpickaxes.admin:
    description: Manage Pickaxe progression, give items, and reload configuration.
    default: op
    children:
      fleetpickaxes.use: true
```
